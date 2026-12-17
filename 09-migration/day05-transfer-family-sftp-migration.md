# ☁️ Migrating SFTP with AWS Transfer Family — AWS Mastery

> **The SFTP server nobody owns is the one that 60 partners depend on.**

---

## 📖 Concept

Every estate has one. It is a Linux box with an uptime of 900 days, a `/home` directory full of company names, and a cron job that moves files somewhere at 2 AM. It appears late in discovery because it has no application owner. It is hard to move for a reason unrelated to technology: the people at the other end are banks, suppliers and logistics companies, and each of them has a change process of their own. If your migration needs 60 partners to change a setting, your migration will take a year.

So the real goal is **a cutover that partners do not notice**. AWS Transfer Family is a managed SFTP, FTPS, FTP and AS2 endpoint that stores files directly in S3 or EFS. To a partner's client, a server is identified by four things: its hostname, its IP address (if their firewall has an allowlist), its **host key**, and the folder layout after login. Keep all four the same and the change is invisible. Miss one and the phone rings.

The host key deserves special attention. The first time a client connects to an SFTP server, it remembers the key. If the key later changes, the client refuses to connect and warns of a possible attack, which is exactly what it should do. Transfer Family lets you import your existing private host key, so the new endpoint presents the same identity as the old one.

Authentication decides how much work the rest will be. The built-in service-managed users support **SSH keys only**. If your partners use passwords, you need a custom identity provider, normally a Lambda function reading from Secrets Manager, or a directory service. Find out on day one, because it changes the design. And remember that behind the endpoint is S3, not a filesystem. Clients that append to files or set timestamps are the ones that will surprise you during testing.

---

## 🏗️ Architecture Snapshot

```
  Partners (no changes on their side)

  acme-bank    globex    initech
      \          |          /
       \         |         /
        v        v        v
     sftp.example.com  (same DNS name, TTL lowered beforehand)
               |
               v
  +--------------------------------------------+
  |  Transfer Family server (VPC endpoint)     |
  |   - Elastic IP per AZ  -> allowlists       |
  |   - imported host key  -> no warnings      |
  |   - security group     -> partner CIDRs    |
  +--------+----------------------+------------+
           |                      |
    who are you?            where do you land?
           |                      |
           v                      v
  SSH keys (service-managed)   Logical home directory
  or Lambda + Secrets Manager  "/" -> s3://partner-files/acme-bank
                                  |
                                  v
                        S3 event -> EventBridge
                                  |
                                  v
                        Lambda / Step Functions
                        (replaces the 2 AM cron job)
```

---

## 💡 Real-World Use Cases

- **Data centre exit:** The SFTP host is the last server in the rack and is blocking decommissioning. It moves with imported keys, and partners only hear about new IP addresses.
- **Replacing polling with events:** A nightly job that scanned an inbox becomes an S3 event that processes each file within seconds of arrival.
- **Audit-ready file exchange:** Structured logs of every login, upload and download, kept in CloudWatch, replace a rotated `/var/log/secure` that nobody ever collected.

---

## 🔧 AWS CLI & Console Examples

### Step 0: learn who really uses the old server

```bash
# On the legacy host: successful logins per user and method, last 90 days
journalctl -u sshd --since "90 days ago" | grep -E 'Accepted (publickey|password)' \
  | awk '{for(i=1;i<=NF;i++) if($i=="for") print $(i+1), $(i-1)}' \
  | sort | uniq -c | sort -rn
# 412 acme-bank publickey
#  88 globex password      <- this line decides your identity provider

# The host keys you need to take with you
ls -l /etc/ssh/ssh_host_*_key
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

### Create the server with fixed IP addresses

```bash
aws transfer create-server \
  --protocols SFTP \
  --identity-provider-type SERVICE_MANAGED \
  --endpoint-type VPC \
  --endpoint-details '{"VpcId":"vpc-0abc1234","SubnetIds":["subnet-0aaa1111","subnet-0bbb2222"],"AddressAllocationIds":["eipalloc-0aaa1111","eipalloc-0bbb2222"],"SecurityGroupIds":["sg-0abc1234"]}' \
  --security-policy-name TransferSecurityPolicy-2024-01 \
  --structured-log-destinations 'arn:aws:logs:ap-south-1:111122223333:log-group:/aws/transfer/sftp:*' \
  --region ap-south-1
```

Name the security policy explicitly. The default can change over time, and a policy that drops an old cipher will drop a partner with it. The 2025 policies add post-quantum key exchange, so test those once everyone is across.

### Bring the old host key

```bash
aws transfer import-host-key \
  --server-id s-01234567890abcdef \
  --host-key-body file://ssh_host_ed25519_key \
  --description "Migrated from legacy SFTP host"

# Import one key per type (RSA, ECDSA, ED25519). Clients remember
# whichever type they negotiated, and you cannot know which one that was.
shred -u ssh_host_ed25519_key
```

### Create a partner who sees only their own folder

```bash
aws transfer create-user \
  --server-id s-01234567890abcdef \
  --user-name acme-bank \
  --role arn:aws:iam::111122223333:role/transfer-acme-bank \
  --home-directory-type LOGICAL \
  --home-directory-mappings '[{"Entry":"/","Target":"/partner-files-prod/acme-bank"}]' \
  --ssh-public-key-body "$(cat acme-bank.pub)"
# LOGICAL hides the bucket name and acts like a chroot.
```

### Copy the existing files, keeping the structure

```bash
aws s3 sync /home/acme-bank/ s3://partner-files-prod/acme-bank/ \
  --exclude '.ssh/*' --exclude '.bash*' --dryrun
# Happy with the list? Remove --dryrun.
# For large trees or repeated syncs, use DataSync instead.
```

### Test before touching DNS

```bash
# Same identity? Compare with the fingerprint from step 0
ssh-keyscan -t ed25519 203.0.113.20 2>/dev/null | ssh-keygen -lf -

# Same experience? Pretend DNS has already moved
sftp -i test_key -o HostKeyAlias=sftp.example.com acme-test@203.0.113.20
```

### Terraform: server, role and locked-down user

```hcl
resource "aws_transfer_server" "sftp" {
  protocols              = ["SFTP"]
  endpoint_type          = "VPC"
  identity_provider_type = "SERVICE_MANAGED"
  security_policy_name   = "TransferSecurityPolicy-2024-01"

  endpoint_details {
    vpc_id                 = var.vpc_id
    subnet_ids             = var.public_subnet_ids
    address_allocation_ids = aws_eip.sftp[*].id
    security_group_ids     = [aws_security_group.sftp.id]
  }

  protocol_details {
    set_stat_option = "ENABLE_NO_OP"   # tolerate clients that set timestamps
  }
}

data "aws_iam_policy_document" "partner" {
  for_each = var.partners

  statement {
    actions   = ["s3:ListBucket"]
    resources = [aws_s3_bucket.files.arn]
    condition {
      test     = "StringLike"
      variable = "s3:prefix"
      values   = ["${each.key}/*", each.key]
    }
  }
  statement {
    actions   = ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"]
    resources = ["${aws_s3_bucket.files.arn}/${each.key}/*"]
  }
}
```

---

## 🔐 Security Best Practices

- **Restrict by source address:** Use a VPC endpoint with a security group that lists partner CIDRs. A public SFTP port gets its first password-guessing attempt within minutes.
- **Use one IAM role per partner, or a session policy:** The logical home directory controls what a user *sees*. The IAM role controls what they can *reach*. You need both to be tight.
- **Scan before you trust:** Partner files are untrusted input. Use GuardDuty Malware Protection for S3 and process only the objects tagged as clean.
- **Handle the private host key like a password:** It lets its holder impersonate your server. Move it over an encrypted channel, import it, and delete every copy.
- **Do not carry plain FTP forward:** Transfer Family supports FTP only inside a VPC, which is a good hint. Use the migration as the reason to retire it.

---

## 😄 Funny Things to Try

> *These are real commands that do unexpected/surprising/amusing things — always safe, always educational.*

```bash
# Find the partner whose relationship ended in 2019 but whose key did not
for u in $(aws transfer list-users --server-id s-01234567890abcdef \
           --query 'Users[].UserName' --output text); do
  last=$(aws s3api list-objects-v2 --bucket partner-files-prod --prefix "$u/" \
         --query 'sort_by(Contents||`[]`,&LastModified)[-1].LastModified' --output text)
  echo "$u last seen: $last"
done

# Read the cryptographic menu your server is offering
aws transfer describe-security-policy \
  --security-policy-name TransferSecurityPolicy-2024-01 \
  --query 'SecurityPolicy.{Kex:SshKexs,Ciphers:SshCiphers}'

# Stop a server, then look at the bill
aws transfer stop-server --server-id s-01234567890abcdef   # test servers only
# It is offline, and it is STILL charging by the hour. Only delete stops that.
```

---

## ⚠️ Gotchas & Tricky Bits

- **You pay for the endpoint, not for the traffic alone:** Each enabled protocol is billed hourly from creation until deletion, even when stopped. For one tiny partner, that can cost more than the server it replaces.
- **Service-managed means SSH keys only:** There is no password option there. Password partners need a Lambda or directory identity provider.
- **S3 is not a filesystem:** Appending to an existing file is not supported, and a rename is a copy plus a delete. Clients that upload as `file.tmp` and then rename will fire your S3 event twice, so filter on the final suffix.
- **"Upload failed" when the file is there:** Many clients, WinSCP included, try to set the timestamp after uploading, and S3 cannot do that. Set `SetStatOption=ENABLE_NO_OP` on the server.
- **Old clients, old algorithms:** A partner on a 2012 SSH library may share no algorithm with a modern policy. Test with each partner before cutover, and agree an end date for any exception.
- **Lower the DNS TTL days ahead:** Dropping it to 60 seconds an hour before cutover does nothing for resolvers already holding a 24-hour answer.
- **Pro Tip:** Keep the old server running after cutover with logins logged but uploads disabled. Whoever still connects has hardcoded the IP address, and now you have their name.

---

## 📸 Console Walkthrough

> *Step-by-step console path with what to look for at each step.*

1. **Navigate to:** `AWS Console → AWS Transfer Family → Servers → Create server`
2. **Look for:** `Choose an endpoint` and pick **VPC hosted** with **Internet facing** access. `Publicly accessible` has no fixed IP addresses.
3. **Key field:** `Server host key` under additional details — paste the legacy key here, or import it right after creation.
4. **Common mistake here:** Accepting a newly generated host key and finding out on cutover night that every partner's automation has stopped.
5. **Then open:** The server's `Users` section, add one test user and log in from outside your network.
6. **Confirm with CLI:**
   ```bash
   aws transfer describe-server --server-id s-01234567890abcdef \
     --query 'Server.{State:State,Endpoint:EndpointType,Policy:SecurityPolicyName,Users:UserCount}'
   aws transfer list-host-keys --server-id s-01234567890abcdef
   ```

---

## 🔗 Related Services

| Service | Why it connects |
|---------|-----------------|
| Amazon S3 | Stores the files and emits the events that replace cron jobs |
| AWS DataSync | Moves the historical files, and keeps syncing them until cutover |
| AWS Secrets Manager | Holds partner passwords for a Lambda identity provider |
| Amazon GuardDuty | Scans uploaded objects for malware before you process them |

---

*Part of the [AWS Mastery](https://github.com/naveenramasamy11/aws-mastery) series.*
