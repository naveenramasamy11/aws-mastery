# ☁️ CloudTrail: Management & Data Events — AWS Mastery

> **"Who deleted it?" is a two-minute question or a two-week argument. The difference is a trail you set up last year.**

---

## 📖 Concept

Every AWS account records its management events for 90 days without any setup. That is **Event history**, and it makes many teams believe they have auditing covered. They do not. It is limited to 90 days, it is searched one Region at a time, it leaves out data events, and it cannot be queried with SQL. The moment somebody asks what happened in August, or who *read* a file rather than who changed a bucket, Event history has nothing to say.

The distinction that matters is the type of event. **Management events** are control plane actions: creating a role, changing a security group, deleting a database. **Data events** are the high-volume actions on what is inside a resource: an S3 `GetObject`, a Lambda `Invoke`, a DynamoDB `GetItem`. Data events are off by default and billed per event, because a busy data lake produces billions of them. Two further types are worth knowing: **Insights events**, which flag unusual call rates or error rates, and **network activity events**, which record API calls made through VPC endpoints, including the ones an endpoint policy denied.

The foundation is an **organization trail**: one trail, created in the management account or a delegated administrator account, that covers every account and every Region and writes to a bucket in a separate log archive account. Member accounts can see it and cannot change it. One copy of management events per account per Region is delivered free, so the main cost is S3 storage. Extra trails that record the same management events are where surprise bills come from.

For analysis, the advice has changed recently. CloudTrail Lake stopped accepting new customers on 31 May 2026. Existing users can carry on, and AWS points everyone else to CloudWatch for similar capabilities. Trails themselves are unaffected. The approach that works for everybody, and that this guide uses, is a trail in S3 queried with Athena.

---

## 🏗️ Architecture Snapshot

```
  AWS Organization

  +------------+  +------------+  +------------+
  | prod acct  |  | dev acct   |  | shared acct|   every Region
  +-----+------+  +-----+------+  +-----+------+
        |               |               |
        +-------- API calls ------------+
                        |
                        v
            +-----------------------+
            |  Organization trail   |   management events: all
            |  (multi-Region)       |   data events: selected only
            +-----+-----------+-----+
                  |           |
     about 5 min  |           |  near real time
                  v           v
  +--------------------+   +-----------------+
  | Log archive acct   |   | EventBridge     |--> alert on root login,
  | S3 + KMS           |   | rules per acct  |    trail stopped, etc.
  | Object Lock        |   +-----------------+
  | digest files (1h)  |
  +---------+----------+
            |
            v
      Athena (SQL, partition projection)
      "who, what, when, from where"
```

---

## 💡 Real-World Use Cases

- **Post-cutover forensics:** An application breaks three days after its migration wave. One query shows the security group change, the role that made it, and the pipeline behind that role.
- **Scoping a leaked key:** When an access key turns up in a public repository, the trail lists every call it made, from which addresses, and what it tried and failed to do.
- **Trimming permissions:** Ninety days of real activity for a role is the evidence you need to replace `AdministratorAccess` with something that matches reality.

---

## 🔧 AWS CLI & Console Examples

### Create the organization trail

```bash
aws cloudtrail create-trail \
  --name org-trail \
  --s3-bucket-name org-trail-logs-444455556666 \
  --is-multi-region-trail \
  --is-organization-trail \
  --enable-log-file-validation \
  --kms-key-id alias/cloudtrail \
  --region ap-south-1

aws cloudtrail start-logging --name org-trail --region ap-south-1
# Creating a trail with the CLI does NOT start it. That second command does.
```

### Record data events for one bucket only, writes only

```bash
aws cloudtrail put-event-selectors \
  --trail-name org-trail \
  --advanced-event-selectors '[
    {"Name":"All management events",
     "FieldSelectors":[{"Field":"eventCategory","Equals":["Management"]}]},
    {"Name":"Writes to payments",
     "FieldSelectors":[
       {"Field":"eventCategory","Equals":["Data"]},
       {"Field":"resources.type","Equals":["AWS::S3::Object"]},
       {"Field":"readOnly","Equals":["false"]},
       {"Field":"resources.ARN","StartsWith":["arn:aws:s3:::payments-prod/"]}]}
  ]'
# This call REPLACES all existing selectors. Keep the management block in.
```

### Quick lookup in Event history

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=DeleteSecurityGroup \
  --max-results 10 \
  --query 'Events[].{When:EventTime,Who:Username,What:Resources[0].ResourceName}' \
  --output table --region ap-south-1
```

### Athena table with partition projection

```sql
CREATE EXTERNAL TABLE cloudtrail_org (
  eventversion string,
  useridentity struct<
    type:string, principalid:string, arn:string, accountid:string,
    invokedby:string, accesskeyid:string, username:string,
    sessioncontext:struct<
      attributes:struct<mfaauthenticated:string, creationdate:string>,
      sessionissuer:struct<type:string, principalid:string, arn:string,
                           accountid:string, username:string>>>,
  eventtime string,
  eventsource string,
  eventname string,
  awsregion string,
  sourceipaddress string,
  useragent string,
  errorcode string,
  errormessage string,
  requestparameters string,
  responseelements string,
  eventid string,
  readonly string,
  eventtype string,
  recipientaccountid string
)
PARTITIONED BY (account string, region string, day string)
ROW FORMAT SERDE 'org.apache.hive.hcatalog.data.JsonSerDe'
STORED AS INPUTFORMAT 'com.amazon.emr.cloudtrail.CloudTrailInputFormat'
OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION 's3://org-trail-logs-444455556666/AWSLogs/o-exampleorgid/'
TBLPROPERTIES (
  'projection.enabled'='true',
  'projection.account.type'='enum',
  'projection.account.values'='111122223333,444455556666',
  'projection.region.type'='enum',
  'projection.region.values'='ap-south-1,ap-southeast-1,us-east-1',
  'projection.day.type'='date',
  'projection.day.format'='yyyy/MM/dd',
  'projection.day.range'='2025/01/01,NOW',
  'storage.location.template'='s3://org-trail-logs-444455556666/AWSLogs/o-exampleorgid/${account}/CloudTrail/${region}/${day}'
);
```

### Three queries worth saving

```sql
-- 1. Everything one access key did in a week
SELECT eventtime, eventsource, eventname, sourceipaddress, errorcode
FROM cloudtrail_org
WHERE day BETWEEN '2026/12/10' AND '2026/12/17'
  AND useridentity.accesskeyid = 'AKIAIOSFODNN7EXAMPLE'
ORDER BY eventtime;

-- 2. Who opened a security group?
SELECT eventtime, useridentity.arn, requestparameters
FROM cloudtrail_org
WHERE day >= '2026/12/01'
  AND eventname = 'AuthorizeSecurityGroupIngress'
  AND requestparameters LIKE '%0.0.0.0/0%';

-- 3. Which roles hit the most access-denied errors?
SELECT useridentity.sessioncontext.sessionissuer.username AS role,
       eventname, count(*) AS denied
FROM cloudtrail_org
WHERE day >= '2026/12/10'
  AND errorcode IN ('AccessDenied', 'Client.UnauthorizedOperation')
GROUP BY 1, 2
ORDER BY denied DESC
LIMIT 20;
```

### Terraform: alert when somebody switches off the lights

```hcl
resource "aws_cloudwatch_event_rule" "trail_tamper" {
  name = "cloudtrail-tampering"
  event_pattern = jsonencode({
    source        = ["aws.cloudtrail"]
    "detail-type" = ["AWS API Call via CloudTrail"]
    detail = {
      eventName = ["StopLogging", "DeleteTrail", "UpdateTrail", "PutEventSelectors"]
    }
  })
}

resource "aws_cloudwatch_event_target" "trail_tamper" {
  rule = aws_cloudwatch_event_rule.trail_tamper.name
  arn  = aws_sns_topic.security.arn
}
```

---

## 🔐 Security Best Practices

- **Put the logs in another account:** An attacker with admin rights in production should have no path to the evidence. Use a log archive account with its own administrators.
- **Enable log file validation:** Hourly signed digest files let you prove that nothing was changed or removed. Security Hub checks this with CloudTrail.4.
- **Stop member accounts from interfering:** An SCP denying `cloudtrail:StopLogging`, `cloudtrail:DeleteTrail` and `cloudtrail:UpdateTrail` covers any additional local trails too.
- **Add Object Lock to the bucket:** Validation tells you that a file was deleted. Object Lock in compliance mode stops it being deleted at all.

```bash
aws cloudtrail validate-logs \
  --trail-arn arn:aws:cloudtrail:ap-south-1:111122223333:trail/org-trail \
  --start-time 2026-12-01T00:00:00Z --end-time 2026-12-02T00:00:00Z
```

---

## 😄 Funny Things to Try

> *These are real commands that do unexpected/surprising/amusing things — always safe, always educational.*

```bash
# Watch CloudTrail record you looking at CloudTrail
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=LookupEvents \
  --max-results 5 --query 'Events[].[EventTime,Username]' --output table
# Run it again in a few minutes and you will find this run as well.

# Discover your most talkative identity in the last 200 events
aws cloudtrail lookup-events --max-items 200 \
  --query 'Events[].Username' --output text | tr '\t' '\n' | sort | uniq -c | sort -rn | head -5
# It is never a human. It is always a monitoring tool.

# Has the trail been quietly failing?
aws cloudtrail get-trail-status --name org-trail \
  --query '{Logging:IsLogging,LastDelivery:LatestDeliveryTime,Error:LatestDeliveryError}'
```

---

## ⚠️ Gotchas & Tricky Bits

- **It is not real time:** Files usually reach S3 within about five minutes of the call, and that is an average, not a promise. For instant reactions, use EventBridge.
- **IAM events live in `us-east-1`:** Calls to global services such as IAM are logged there. Searching Event history in Mumbai for `CreateUser` returns nothing and looks like missing data.
- **A trail bucket that records itself is a loop:** If you log S3 data events for all buckets, every log delivery creates another event. Exclude the trail bucket.
- **`put-event-selectors` overwrites:** Adding a data event selector without repeating the management selector switches off management logging on that trail.
- **The session name is the real identity:** For assumed roles, the ARN ends in the session name. If every pipeline uses `session1`, you will know the role and never the person. Enforce a meaningful `sts:RoleSessionName`.
- **A second trail for management events is billed:** The first copy is free and later ones are not. Look for old trails left by security tools after every account onboarding.
- **Pro Tip:** Build the Athena table and save the three queries today, then run each one once. During an incident you want to change a date, not debug a SerDe.

---

## 📸 Console Walkthrough

> *Step-by-step console path with what to look for at each step.*

1. **Navigate to:** `AWS Console → CloudTrail → Trails → org-trail`
2. **Look for:** `Trail logging: Logging`, `Multi-region trail: Yes` and `Apply trail to my organization`.
3. **Key field:** `Data events` — confirm the selector names specific resources, not "all current and future S3 buckets".
4. **Common mistake here:** Choosing `Read` and `Write` for a data lake bucket because it feels thorough. Estimate the request volume first.
5. **Then open:** `Event history` and remove the default `Read-only: false` filter if you are hunting for reconnaissance activity such as `List*` and `Describe*` calls.
6. **Confirm with CLI:**
   ```bash
   aws cloudtrail get-event-selectors --trail-name org-trail
   aws cloudtrail describe-trails \
     --query 'trailList[].{Name:Name,Org:IsOrganizationTrail,Multi:IsMultiRegionTrail,Validate:LogFileValidationEnabled}'
   ```

---

## 🔗 Related Services

| Service | Why it connects |
|---------|-----------------|
| Amazon Athena | Turns a bucket of JSON into an investigation you can run in SQL |
| Amazon EventBridge | Reacts to a specific API call soon after it happens |
| Amazon GuardDuty | Analyses its own feed of CloudTrail events for threats, with no trail needed |
| AWS Config | Shows what the resource looked like before and after the call |

---

*Part of the [AWS Mastery](https://github.com/naveenramasamy11/aws-mastery) series.*
