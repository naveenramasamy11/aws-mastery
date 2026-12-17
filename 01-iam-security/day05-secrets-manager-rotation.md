# ☁️ Secrets Manager Rotation Without Outages — AWS Mastery

> **Rotating a password is easy. Rotating it while 40 pods are holding the old one is the actual job.**

---

## 📖 Concept

Most teams adopt Secrets Manager for storage and stop there. The secret moves out of a config file, everyone feels better, and the password itself stays unchanged for three years. That is an improvement in *where* the credential lives, not in *how long a leaked copy stays useful*. Rotation is the part that limits the damage, and it is also the part that people switch on once, break production with, and never touch again.

The reason it breaks things is that a database password lives in two places that cannot be updated atomically: the database and every client that cached it. Secrets Manager deals with this through **version staging labels**. A secret is not one value; it is a set of versions, and labels point at them. `AWSCURRENT` is what callers get by default, `AWSPENDING` is the candidate being tested, and `AWSPREVIOUS` is the last known good value. Rotation is really just a careful label move at the end of a four-step Lambda: `createSecret`, `setSecret`, `testSecret`, `finishSecret`.

The choice that decides whether users notice is the **rotation strategy**. With *single-user* rotation, the Lambda changes the password of the one user your application logs in as. Between the password change and the moment each client refreshes its cache, new connections fail. With *alternating-users* rotation, two database users exist (`orders_app` and `orders_app_clone`), and each rotation updates the one that is not in use before switching the label to it. The old credential keeps working until the next cycle. For anything with a connection pool, alternating users is the strategy you want.

There is also a third path that removes the Lambda altogether. For RDS and Aurora **master user** passwords, `--manage-master-user-password` makes the service own the secret and rotate it (every seven days by default) with no function to patch. It covers the master user only, so application users still need their own plan, or better, IAM database authentication with no stored password at all.

---

## 🏗️ Architecture Snapshot

```
                Alternating-users rotation

  Rotation schedule (cron, UTC)
            |
            v
  +----------------------+     1. createSecret  -> new version, AWSPENDING
  |  Rotation Lambda     |     2. setSecret     -> ALTER USER on the idle user
  |  (in VPC, same       |     3. testSecret    -> log in with AWSPENDING
  |   subnets as DB)     |     4. finishSecret  -> move AWSCURRENT label
  +----+------------+----+
       |            |
       |            +---------------------> Secrets Manager
       v                                    (needs VPC endpoint or NAT)
  +-----------+
  |  RDS /    |    Before: AWSCURRENT = orders_app        (in use)
  |  Aurora   |            AWSPREVIOUS = orders_app_clone (idle)
  +-----------+    After:  AWSCURRENT = orders_app_clone  (new password)
       ^                   AWSPREVIOUS = orders_app       (still valid!)
       |
  +----+-------------------------------+
  |  EKS pods with connection pools    |  Old connections keep working;
  |  cache the secret, refresh on TTL  |  new ones pick up the new user
  +------------------------------------+
```

---

## 💡 Real-World Use Cases

- **Post-migration password cleanup:** Databases that arrive through DMS often bring application users whose passwords are also written in an old wiki page. Move each one to Secrets Manager at cutover and rotate it in the first week, so the on-premises copy becomes worthless.
- **Credentials for many EKS services:** Give each service its own secret and its own IRSA or Pod Identity role, so a compromised pod can read one credential instead of every credential in the namespace.
- **Regional failover:** Replicate the secret to the DR Region along with an Aurora Global Database. Rotation runs on the primary and the replica follows, so the standby application does not start up with a stale password.

---

## 🔧 AWS CLI & Console Examples

### Create a secret with a customer managed key and a DR replica

```bash
aws secretsmanager create-secret \
  --name prod/orders/db \
  --secret-string file://orders-db.json \
  --kms-key-id alias/orders-secrets \
  --add-replica-regions Region=ap-southeast-1 \
  --region ap-south-1

# orders-db.json (delete it afterwards, and never commit it):
# {
#   "engine": "postgres",
#   "host": "orders.cluster-abc.ap-south-1.rds.amazonaws.com",
#   "username": "orders_app",
#   "password": "generated-value",
#   "dbname": "orders",
#   "port": 5432,
#   "masterarn": "arn:aws:secretsmanager:..."
# }
# The alternating-users template reads masterarn to find the superuser secret.
```

Using `file://` keeps the password out of your shell history and out of the process list.

### Turn rotation on, but not this second

```bash
aws secretsmanager rotate-secret \
  --secret-id prod/orders/db \
  --rotation-lambda-arn arn:aws:lambda:ap-south-1:111122223333:function:orders-rotation \
  --rotation-rules '{"ScheduleExpression":"cron(0 20 ? * SUN *)","Duration":"2h"}' \
  --no-rotate-immediately

# The cron is UTC: Sunday 20:00 UTC is Monday 01:30 IST.
# Without --no-rotate-immediately, the first rotation starts NOW.
```

### Check what rotation actually did

```bash
aws secretsmanager describe-secret \
  --secret-id prod/orders/db \
  --query '{Rotation:RotationEnabled,Last:LastRotatedDate,Next:NextRotationDate,Stages:VersionIdsToStages}'

# A healthy secret has AWSCURRENT and AWSPREVIOUS on different versions.
# AWSPENDING sitting alone on its own version means a rotation died halfway.
```

### Roll back by moving the label

```bash
CUR=$(aws secretsmanager get-secret-value --secret-id prod/orders/db \
  --version-stage AWSCURRENT --query VersionId --output text)
PREV=$(aws secretsmanager get-secret-value --secret-id prod/orders/db \
  --version-stage AWSPREVIOUS --query VersionId --output text)

aws secretsmanager update-secret-version-stage \
  --secret-id prod/orders/db \
  --version-stage AWSCURRENT \
  --move-to-version-id "$PREV" \
  --remove-from-version-id "$CUR"

# This only helps if the previous password still works in the database.
# With alternating users it does. With single-user rotation it does not.
```

### Skip the Lambda for RDS master users

```bash
aws rds create-db-instance \
  --db-instance-identifier orders \
  --db-instance-class db.r7g.large \
  --engine postgres \
  --allocated-storage 100 \
  --master-username dbadmin \
  --manage-master-user-password \
  --master-user-secret-kms-key-id alias/orders-secrets
```

### Terraform: secret, rotation and permission to invoke

```hcl
resource "aws_secretsmanager_secret" "orders" {
  name                    = "prod/orders/db"
  kms_key_id              = aws_kms_key.secrets.arn
  recovery_window_in_days = 30
}

resource "aws_lambda_permission" "rotation" {
  statement_id   = "AllowSecretsManager"
  action         = "lambda:InvokeFunction"
  function_name  = aws_lambda_function.rotation.function_name
  principal      = "secretsmanager.amazonaws.com"
  source_account = data.aws_caller_identity.current.account_id
}

resource "aws_secretsmanager_secret_rotation" "orders" {
  secret_id           = aws_secretsmanager_secret.orders.id
  rotation_lambda_arn = aws_lambda_function.rotation.arn
  rotate_immediately  = false

  rotation_rules {
    schedule_expression = "cron(0 20 ? * SUN *)"
    duration            = "2h"
  }

  depends_on = [aws_lambda_permission.rotation]
}
# Leave the secret VALUE out of Terraform. Anything set through
# aws_secretsmanager_secret_version.secret_string ends up in state.
```

### Python: refresh on auth failure, not only on a timer

```python
import json
import time

import boto3
import psycopg

sm = boto3.client("secretsmanager", region_name="ap-south-1")
_cache = {"value": None, "expires": 0.0}


def get_creds(force=False):
    if force or time.time() > _cache["expires"]:
        raw = sm.get_secret_value(SecretId="prod/orders/db")["SecretString"]
        _cache.update(value=json.loads(raw), expires=time.time() + 300)
    return _cache["value"]


def connect():
    for attempt in range(2):
        c = get_creds(force=attempt > 0)
        try:
            return psycopg.connect(
                host=c["host"], user=c["username"],
                password=c["password"], dbname=c["dbname"],
                connect_timeout=5,
            )
        except psycopg.OperationalError:
            if attempt == 1:
                raise
```

That one forced refresh turns most rotation incidents into a single slow request.

---

## 🔐 Security Best Practices

- **Use a customer managed KMS key for anything shared:** The default `aws/secretsmanager` key cannot be used from another account, and you cannot edit its policy. With your own key, reading the secret needs both the secret permission and `kms:Decrypt`.
- **Add `--block-public-policy` whenever you attach a resource policy:** It rejects policies that grant broad access before they take effect.
- **Scope reads by path or tag:** `arn:aws:secretsmanager:ap-south-1:111122223333:secret:prod/orders/*` for the orders role, never `secret:*`.
- **Alarm on failed rotations:** Security Hub checks whether rotation is enabled (SecretsManager.1) and whether it is succeeding (SecretsManager.2). The second one is the finding that matters, because a rotation that fails quietly is worse than none.

```bash
aws secretsmanager validate-resource-policy \
  --secret-id prod/orders/db \
  --resource-policy file://policy.json

aws secretsmanager put-resource-policy \
  --secret-id prod/orders/db \
  --resource-policy file://policy.json \
  --block-public-policy
```

---

## 😄 Funny Things to Try

> *These are real commands that do unexpected/surprising/amusing things — always safe, always educational.*

```bash
# Use a managed enterprise security service as a password generator
aws secretsmanager get-random-password \
  --password-length 40 --exclude-punctuation \
  --query RandomPassword --output text
# Nothing is stored. You just asked AWS to mash the keyboard for you.

# The wall of shame: secrets that have never heard of rotation
aws secretsmanager list-secrets \
  --query 'SecretList[?RotationEnabled!=`true`].Name' --output table

# Find secrets nobody has read since your last haircut
aws secretsmanager list-secrets \
  --query 'sort_by(SecretList[?LastAccessedDate],&LastAccessedDate)[:10].[Name,LastAccessedDate]' \
  --output table
# Each one bills monthly for the privilege of being forgotten.
```

---

## ⚠️ Gotchas & Tricky Bits

- **Enabling rotation rotates immediately:** Unless you pass `--no-rotate-immediately`, saving the configuration at 11 AM changes the production password at 11 AM.
- **The Lambda needs two network paths:** It has to reach the database *and* the Secrets Manager API. In private subnets with no NAT and no interface endpoint, it simply times out, which looks like a database problem.
- **Environment variables never refresh:** A Kubernetes pod that received the secret through `env` keeps the old value until it restarts. Mounted files from the Secrets Store CSI driver can be updated in place, but only if rotation reconciliation is enabled and your app re-reads the file.
- **ARNs end with six random characters:** Secrets Manager adds a suffix such as `-a1B2c3`. An IAM policy that names the secret without it needs a trailing `-??????`, otherwise it matches nothing.
- **Deletion is delayed, and so is reuse:** The recovery window is 7 to 30 days, and the name stays taken throughout. This is why `terraform destroy` followed by `apply` fails with a message about a secret scheduled for deletion.
- **Pro Tip:** Trigger rotation manually, twice in a row, in staging. The first run proves the Lambda works. The second proves the *alternate* user works, which is where missing grants on the cloned user show up.

---

## 📸 Console Walkthrough

> *Step-by-step console path with what to look for at each step.*

1. **Navigate to:** `AWS Console → Secrets Manager → Secrets → prod/orders/db → Rotation`
2. **Look for:** `Rotation status`, then `Last rotated date`. Enabled with an old date means it is failing.
3. **Key field:** `Window duration` — set it so the rotation ends inside your change window, because Secrets Manager may start at any point within it.
4. **Common mistake here:** Choosing single-user rotation for a busy connection pool because it is the simpler option on the page.
5. **Confirm with CLI:**
   ```bash
   aws secretsmanager describe-secret --secret-id prod/orders/db \
     --query '[RotationEnabled,LastRotatedDate,NextRotationDate]'
   ```
6. **If it failed:** Open the rotation function's CloudWatch log group and look for the last step it printed. `setSecret` failures are usually grants, and `testSecret` failures are usually network or TLS.

---

## 🔗 Related Services

| Service | Why it connects |
|---------|-----------------|
| AWS KMS | Encrypts every version, and its key policy is your second access gate |
| Amazon RDS / Aurora | Manages and rotates the master password natively, with no Lambda |
| AWS Systems Manager Parameter Store | A cheaper home for config and static values that do not need rotation |
| Amazon EKS (Secrets Store CSI driver) | Mounts secrets as files so that pods can see updated values |

---

*Part of the [AWS Mastery](https://github.com/naveenramasamy11/aws-mastery) series.*
