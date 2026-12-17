# ☁️ Budgets, Budget Actions & Data Exports (CUR 2.0) — AWS Mastery

> **A budget alert that arrives after the money is gone is a receipt.**

---

## 📖 Concept

Cost control on AWS has three jobs, and different tools do each one. You need to **explain** spending, **predict** it and **stop** it. Cost Explorer explains it well enough for a conversation. AWS Budgets predicts and warns. Budget Actions can stop it. And when the question gets specific, such as "which EKS namespace caused the increase in cross-AZ traffic in week two?", only the raw line items will do. Those come from the Cost and Usage Report, now delivered as **CUR 2.0** through AWS Data Exports.

Most budgets are set up once, on actual spend, at 100%. By the time that alert fires, the budget has been spent. The useful alert is the **forecasted** one: it fires on the 9th of the month because the trend says you will pass the limit on the 26th, while there is still time to act. Use both kinds, with actual spend alerts at lower thresholds and the forecast alert at 100%.

**Budget Actions** turn a warning into a brake. When a threshold is crossed, AWS Budgets can attach an IAM policy, attach an SCP, or run a Systems Manager automation that stops chosen EC2 or RDS instances. Each action runs automatically or waits for approval. For sandbox accounts, the automatic kind is excellent: new compute stops, existing work carries on, and nobody has to play the villain. For production, use notifications or approval only, because an outage costs more than an overspend.

What none of this does is work in real time. Billing data refreshes a few times a day, so a budget can trail reality by eight hours or more. Budgets protect you from a bad *week*. For a bad *afternoon*, you need service quotas, SCPs that limit instance types, and alarms on usage metrics.

---

## 🏗️ Architecture Snapshot

```
  Usage in every account
        |
        v
  Billing pipeline (refreshes a few times per day)
        |
        +--------------------+---------------------------+
        |                    |                           |
        v                    v                           v
  Cost Explorer         AWS Budgets                Data Exports
  EXPLAIN (quick)       PREDICT + STOP             EXPLAIN (deep)
                             |                           |
                  50% actual | email                     v
                  80% actual | Slack/SNS           S3 (Parquet)
             100% forecasted | email + owner             |
                 100% actual | ACTION                    v
                             |                        Athena
            +----------------+---------------+           |
            |                |               |           v
        IAM policy          SCP          SSM stop    Dashboards,
        "no new             on the       EC2 / RDS   chargeback,
         compute"           OU                       EKS split cost
```

---

## 💡 Real-World Use Cases

- **Sandbox guardrail:** Each developer account has a 500 USD monthly budget. At 100% actual, a policy that denies new compute is attached to the developer role, and it is removed when the next period starts.
- **The double-running cost of migration:** During migration waves you pay for the old estate and the new one. A budget per wave, filtered by a `MigrationWave` tag, shows which waves have not decommissioned their leftovers.
- **Chargeback for shared EKS clusters:** Split cost allocation data in CUR 2.0 divides node cost among pods, so platform teams can show each team its share, including what it requested and never used.

---

## 🔧 AWS CLI & Console Examples

### Create a budget with a forecast alert

```bash
aws budgets create-budget \
  --account-id 111122223333 \
  --budget '{"BudgetName":"sandbox","BudgetLimit":{"Amount":"500","Unit":"USD"},"TimeUnit":"MONTHLY","BudgetType":"COST"}' \
  --notifications-with-subscribers '[
    {"Notification":{"NotificationType":"ACTUAL","ComparisonOperator":"GREATER_THAN","Threshold":80,"ThresholdType":"PERCENTAGE"},
     "Subscribers":[{"SubscriptionType":"EMAIL","Address":"finops@example.com"}]},
    {"Notification":{"NotificationType":"FORECASTED","ComparisonOperator":"GREATER_THAN","Threshold":100,"ThresholdType":"PERCENTAGE"},
     "Subscribers":[{"SubscriptionType":"EMAIL","Address":"finops@example.com"}]}
  ]'
```

### Attach a brake

```bash
# The budget needs an ACTUAL notification at 100% as well as this action
aws budgets create-budget-action \
  --account-id 111122223333 \
  --budget-name sandbox \
  --notification-type ACTUAL \
  --action-type APPLY_IAM_POLICY \
  --action-threshold ActionThresholdValue=100,ActionThresholdType=PERCENTAGE \
  --definition '{"IamActionDefinition":{"PolicyArn":"arn:aws:iam::111122223333:policy/DenyNewCompute","Roles":["SandboxDeveloper"]}}' \
  --execution-role-arn arn:aws:iam::111122223333:role/budgets-action \
  --approval-model AUTOMATIC \
  --subscribers SubscriptionType=EMAIL,Address=finops@example.com
```

The `DenyNewCompute` policy blocks starting things, never stopping them:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "NoNewSpend",
    "Effect": "Deny",
    "Action": [
      "ec2:RunInstances",
      "ec2:StartInstances",
      "rds:CreateDBInstance",
      "rds:StartDBInstance",
      "eks:CreateNodegroup",
      "sagemaker:CreateEndpoint"
    ],
    "Resource": "*"
  }]
}
```

### Undo an action

```bash
aws budgets execute-budget-action \
  --account-id 111122223333 --budget-name sandbox \
  --action-id 11111111-2222-3333-4444-555555555555 \
  --execution-type REVERSE_BUDGET_ACTION
```

### See every budget against its forecast

```bash
aws budgets describe-budgets --account-id 111122223333 \
  --query 'Budgets[].{Name:BudgetName,Limit:BudgetLimit.Amount,Actual:CalculatedSpend.ActualSpend.Amount,Forecast:CalculatedSpend.ForecastedSpend.Amount}' \
  --output table
```

### Create a CUR 2.0 export with EKS split cost data

```bash
cat > export.json <<'EOF'
{
  "Name": "cur2-daily",
  "DataQuery": {
    "QueryStatement": "SELECT line_item_usage_account_id, line_item_usage_start_date, line_item_product_code, line_item_usage_type, line_item_operation, line_item_line_item_type, line_item_resource_id, line_item_usage_amount, line_item_unblended_cost, resource_tags, split_line_item_parent_resource_id, split_line_item_split_cost, split_line_item_unused_cost FROM COST_AND_USAGE_REPORT",
    "TableConfigurations": {
      "COST_AND_USAGE_REPORT": {
        "TIME_GRANULARITY": "DAILY",
        "INCLUDE_RESOURCES": "TRUE",
        "INCLUDE_SPLIT_COST_ALLOCATION_DATA": "TRUE"
      }
    }
  },
  "DestinationConfigurations": {
    "S3Destination": {
      "S3Bucket": "finops-cur-111122223333",
      "S3Prefix": "cur2",
      "S3Region": "ap-south-1",
      "S3OutputConfigurations": {
        "OutputType": "CUSTOM",
        "Format": "PARQUET",
        "Compression": "PARQUET",
        "Overwrite": "OVERWRITE_REPORT"
      }
    }
  },
  "RefreshCadence": { "Frequency": "SYNCHRONOUS" }
}
EOF

aws bcm-data-exports create-export \
  --region us-east-1 --export file://export.json
# The API lives in us-east-1 even when the bucket is in Mumbai.
# Opt in to split cost allocation data in Cost Management preferences first.
```

### Athena: where did the money go this month?

```sql
-- Top 20 resources by unblended cost
SELECT line_item_product_code  AS service,
       line_item_resource_id   AS resource,
       round(sum(line_item_unblended_cost), 2) AS usd
FROM cur2
WHERE line_item_usage_start_date >= date '2026-12-01'
  AND line_item_line_item_type = 'Usage'
GROUP BY 1, 2
ORDER BY usd DESC
LIMIT 20;

-- Cross-AZ traffic, the charge nobody remembers ordering
SELECT line_item_usage_account_id AS account,
       round(sum(line_item_usage_amount), 0)   AS gb,
       round(sum(line_item_unblended_cost), 2) AS usd
FROM cur2
WHERE line_item_usage_type LIKE '%DataTransfer-Regional-Bytes'
  AND line_item_usage_start_date >= date '2026-12-01'
GROUP BY 1
ORDER BY usd DESC;
```

### Terraform: one budget per account from a map

```hcl
resource "aws_budgets_budget" "account" {
  for_each     = var.account_budgets   # { "sandbox-1" = { id = "...", usd = 500 } }
  name         = each.key
  budget_type  = "COST"
  limit_amount = tostring(each.value.usd)
  limit_unit   = "USD"
  time_unit    = "MONTHLY"

  cost_filter {
    name   = "LinkedAccount"
    values = [each.value.id]
  }

  notification {
    comparison_operator        = "GREATER_THAN"
    notification_type          = "FORECASTED"
    threshold                  = 100
    threshold_type             = "PERCENTAGE"
    subscriber_email_addresses = ["finops@example.com"]
  }
}
```

---

## 🔐 Security Best Practices

- **A cost spike is a security signal:** Stolen credentials are often used for crypto mining in Regions you never touch. Create a budget filtered to unused Regions with a limit of 1 USD, and send it to the security team.
- **Keep the action role narrow:** The budgets execution role can attach policies, which makes it a privilege escalation path. Allow only the specific policy ARN and the specific target roles.
- **Treat the export bucket as confidential:** CUR data reveals account IDs, resource names, tags and usage volumes. Block public access, encrypt it, and limit readers to the FinOps role.
- **Deny unused Regions with an SCP as well:** A budget tells you about abuse. An SCP prevents it.

---

## 😄 Funny Things to Try

> *These are real commands that do unexpected/surprising/amusing things — always safe, always educational.*

```bash
# Ask AWS to predict the future (end date is exclusive, start must be today or later)
aws ce get-cost-forecast \
  --time-period Start=2026-12-18,End=2027-01-01 \
  --metric UNBLENDED_COST --granularity MONTHLY \
  --query Total.Amount --output text
# A crystal ball with a confidence interval.

# Your top five services, in order of regret
aws ce get-cost-and-usage \
  --time-period Start=2026-12-01,End=2026-12-17 \
  --granularity MONTHLY --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE \
  --query 'reverse(sort_by(ResultsByTime[0].Groups,&to_number(Metrics.UnblendedCost.Amount)))[:5].[Keys[0],Metrics.UnblendedCost.Amount]' \
  --output table

# Each Cost Explorer API call costs 0.01 USD.
# Yes, you are paying to find out what you are paying.
```

---

## ⚠️ Gotchas & Tricky Bits

- **Budgets run hours behind:** Billing data updates up to three times a day. A runaway GPU fleet started on Friday evening can be a large number before the first email arrives.
- **Forecasts need history:** A new account needs around five weeks of usage before forecast alerts work. Use actual thresholds until then.
- **Stopping instances does not stop storage:** An SSM stop action halts compute, while EBS volumes, Elastic IPs and snapshots go on billing. A stopped RDS instance starts itself again after seven days.
- **Credits can hide the truth:** With credits included, a budget may show zero spend while real usage climbs, and then the credits expire. Exclude credits on at least one budget.
- **SCP actions come from the management account:** They attach to accounts or OUs in your organization, and SCPs never affect the management account itself.
- **CUR totals can look doubled:** With split cost allocation data turned on, pod lines sit next to the EC2 lines they were derived from. Use `line_item_unblended_cost` for totals and the `split_line_item_*` columns for allocation. Never add them together.
- **Pro Tip:** Set the export up today, even if you have no plans for it. Backfill is limited and needs a support case, and the month you want to analyse is always the one before you switched it on.

---

## 📸 Console Walkthrough

> *Step-by-step console path with what to look for at each step.*

1. **Navigate to:** `AWS Console → Billing and Cost Management → Budgets → Create budget`
2. **Look for:** `Customize (advanced)`, because the templates hide the filters and actions.
3. **Key field:** `Budget scope → Filter specific AWS cost dimensions` — one budget per account, team tag or migration wave beats one large budget for everything.
4. **Then:** On the `Attach actions` step, choose the execution role and decide whether the action runs automatically.
5. **Common mistake here:** Using an action to stop production databases. Test every action in a sandbox account first, including the reversal.
6. **Confirm with CLI:**
   ```bash
   aws budgets describe-budget-actions-for-budget \
     --account-id 111122223333 --budget-name sandbox \
     --query 'Actions[].{Type:ActionType,Status:Status,Approval:ApprovalModel}'
   aws bcm-data-exports list-exports --region us-east-1
   ```

---

## 🔗 Related Services

| Service | Why it connects |
|---------|-----------------|
| AWS Cost Anomaly Detection | Catches unusual patterns that stay below a budget threshold |
| AWS Cost Explorer | Fast visual answers before you turn to SQL |
| Amazon Athena | Queries CUR 2.0 Parquet files directly in S3 |
| AWS Organizations | Supplies the SCPs that budget actions attach |

---

*Part of the [AWS Mastery](https://github.com/naveenramasamy11/aws-mastery) series.*
