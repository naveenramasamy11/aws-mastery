# ☁️ Bucket Policies, Block Public Access & Encryption — AWS Mastery

> **S3 access denied is never one answer. It is up to six separate gates, and the error message will not tell you which one closed.**

---

## 📖 Concept

S3 is older than IAM, and its access model shows it. There were ACLs first, then bucket policies, then IAM policies, then Block Public Access, then Access Points, and all of them still exist. The secret to staying sane is that you can now switch off the oldest layer and reason about the rest in a fixed order.

New buckets have shipped with sensible defaults since April 2023: Block Public Access is on and ACLs are disabled through the `BucketOwnerEnforced` ownership setting. Buckets created before that kept whatever they had, and those are the ones that show up in migrations and audits. With ACLs disabled, the bucket owner owns every object no matter who uploaded it, and policies alone decide access. That removes the classic bug where a partner account writes a file into your bucket and you cannot read your own data.

For what remains, one rule does most of the work. **Within the same account, an allow from either the IAM policy or the bucket policy is enough. Across accounts, you need both.** An explicit deny anywhere beats everything. Block Public Access sits on top as a safety net: it does not care who wrote the policy, only whether the result would be public.

Encryption is the last gate, and it is the one people forget is an access control. Everything is encrypted with SSE-S3 by default, which is transparent to anyone with `s3:GetObject`. Switch to SSE-KMS and each reader also needs `kms:Decrypt` on the key. That is useful for sensitive data and a common cause of mystery 403s. And since April 2026, customer-provided keys (SSE-C) are blocked by default on new buckets, which closes off a trick attackers used to hold objects to ransom with a key only they had.

---

## 🏗️ Architecture Snapshot

```
  GET s3://payments-prod/2026/12/report.csv
        |
        v
  1. SCP / RCP .................. org-wide ceiling, applies first
        |
  2. Explicit deny anywhere? .... yes -> 403, finished
        |
  3. Block Public Access ........ is the request only allowed publicly?
        |
  4. Identity policy + bucket policy
        |      same account : one allow is enough
        |      cross-account: BOTH must allow
        |
  5. VPC endpoint policy ........ only if the request came through one
        |
  6. KMS key policy ............. only for SSE-KMS objects
        |
        v
     200 OK


  SSE-KMS without a Bucket Key         SSE-KMS with a Bucket Key

  object 1 --> KMS call                object 1 -+
  object 2 --> KMS call                object 2 -+-> bucket-level key --> KMS
  object 3 --> KMS call                object 3 -+   (short-lived)
  1M objects = 1M requests             up to 99% fewer KMS requests
```

---

## 💡 Real-World Use Cases

- **Landing bucket for a migration:** Several source accounts push database exports into one bucket. `BucketOwnerEnforced` means the target team owns every file immediately, with no ACL negotiations.
- **Data lake with a hard perimeter:** A deny on any principal outside the organization protects the bucket even when somebody later adds an over-generous allow.
- **Regulated data:** A dedicated KMS key for a payments bucket means access can be cut off in one place, and every decryption is recorded in CloudTrail.

---

## 🔧 AWS CLI & Console Examples

### Bring an old bucket up to the modern default

```bash
B=payments-prod-111122223333

# 1. See what the ACL grants today, BEFORE disabling ACLs
aws s3api get-bucket-acl --bucket $B

# 2. Disable ACLs
aws s3api put-bucket-ownership-controls --bucket $B \
  --ownership-controls 'Rules=[{ObjectOwnership=BucketOwnerEnforced}]'

# 3. Close the public door
aws s3api put-public-access-block --bucket $B \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

### Do it once for the whole account

```bash
aws s3control put-public-access-block \
  --account-id 111122223333 \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
# The most restrictive setting wins, so a bucket cannot opt out of this.
```

### A bucket policy made of denies

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "TlsOnly",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::payments-prod-111122223333",
        "arn:aws:s3:::payments-prod-111122223333/*"
      ],
      "Condition": { "Bool": { "aws:SecureTransport": "false" } }
    },
    {
      "Sid": "OurOrgOnly",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::payments-prod-111122223333",
        "arn:aws:s3:::payments-prod-111122223333/*"
      ],
      "Condition": {
        "StringNotEqualsIfExists": { "aws:PrincipalOrgID": "o-exampleorgid" },
        "BoolIfExists": { "aws:PrincipalIsAWSService": "false" }
      }
    }
  ]
}
```

```bash
aws s3api put-bucket-policy --bucket $B --policy file://policy.json
aws s3api get-bucket-policy-status --bucket $B --query PolicyStatus.IsPublic
# false
```

The `aws:PrincipalIsAWSService` condition is what keeps CloudTrail and load balancer log delivery working. Leave it out and those logs stop arriving without any error on your side.

### Default encryption: SSE-KMS, Bucket Key on, SSE-C off

```bash
cat > enc.json <<'EOF'
{
  "Rules": [{
    "ApplyServerSideEncryptionByDefault": {
      "SSEAlgorithm": "aws:kms",
      "KMSMasterKeyID": "arn:aws:kms:ap-south-1:111122223333:key/1111aaaa-22bb-33cc-44dd-5555eeee6666"
    },
    "BucketKeyEnabled": true,
    "BlockedEncryptionTypes": { "EncryptionType": ["SSE-C"] }
  }]
}
EOF
aws s3api put-bucket-encryption --bucket $B \
  --server-side-encryption-configuration file://enc.json
```

### Check how one object is really encrypted

```bash
aws s3api head-object --bucket $B --key 2026/12/report.csv \
  --query '{Enc:ServerSideEncryption,Key:SSEKMSKeyId,BucketKey:BucketKeyEnabled}'
# Changing the bucket default only affects NEW objects.
# Older objects keep their original encryption until they are rewritten.
```

### Terraform: the whole baseline

```hcl
resource "aws_s3_bucket" "payments" {
  bucket = "payments-prod-111122223333"
}

resource "aws_s3_bucket_ownership_controls" "payments" {
  bucket = aws_s3_bucket.payments.id
  rule { object_ownership = "BucketOwnerEnforced" }
}

resource "aws_s3_bucket_public_access_block" "payments" {
  bucket                  = aws_s3_bucket.payments.id
  block_public_acls       = true
  ignore_public_acls      = true
  block_public_policy     = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_server_side_encryption_configuration" "payments" {
  bucket = aws_s3_bucket.payments.id
  rule {
    bucket_key_enabled = true
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.payments.arn
    }
  }
}
```

---

## 🔐 Security Best Practices

- **Turn on Block Public Access at account level:** This is Security Hub control S3.1. Serve public websites through CloudFront with Origin Access Control, so the bucket itself never has to be public.
- **Deny plain HTTP:** Security Hub control S3.5 checks for the `aws:SecureTransport` statement shown above.
- **Write perimeters as denies:** Allows accumulate over the years. A deny on principals outside your organization keeps holding no matter what gets added next to it.
- **Use your own KMS key for cross-account data:** Objects encrypted with the AWS managed `aws/s3` key cannot be read from another account, because you cannot edit that key's policy.
- **Pin the expected owner in scripts:** Adding `--expected-bucket-owner 111122223333` makes the call fail if the bucket name now belongs to someone else.

---

## 😄 Funny Things to Try

> *These are real commands that do unexpected/surprising/amusing things — always safe, always educational.*

```bash
# Try to make a bucket public and watch AWS politely refuse
aws s3api put-bucket-acl --bucket $B --acl public-read
# An error occurred (AccessControlListNotSupported): The bucket does not allow ACLs
# The door is not locked. The door has been removed.

# Ask every bucket whether it thinks it is public
for b in $(aws s3api list-buckets --query 'Buckets[].Name' --output text); do
  s=$(aws s3api get-bucket-policy-status --bucket "$b" \
      --query PolicyStatus.IsPublic --output text 2>/dev/null || echo "no policy")
  echo "$b: $s"
done

# Ask for a file that does not exist, using a role without s3:ListBucket
aws s3api head-object --bucket $B --key definitely-not-here.txt
# 403, not 404. S3 will not even confirm that the file is missing.
```

---

## ⚠️ Gotchas & Tricky Bits

- **A missing object can look like a permission error:** Without `s3:ListBucket`, S3 returns 403 for keys that do not exist. Check for a typo in the key before you rewrite the policy.
- **Two ARNs, two kinds of action:** `s3:ListBucket` applies to `arn:aws:s3:::bucket`, and `s3:GetObject` applies to `arn:aws:s3:::bucket/*`. Using only one of them is the most common broken policy there is.
- **You can lock yourself out:** A deny tied to a VPC endpoint (`aws:SourceVpce`) also blocks the console, Terraform and your own admin role. The account root user can still delete the bucket policy, so make sure you can get to it.
- **Bucket Keys change the encryption context:** KMS sees the *bucket* ARN rather than the object ARN. Key policies that match on the object ARN stop working when you turn Bucket Keys on.
- **SSE-C clients now get 403 on new buckets:** An old backup tool that supplies its own keys may fail after you move it to a fresh bucket. You can unblock SSE-C in the encryption configuration, but moving to SSE-KMS is usually the better fix.
- **Pro Tip:** For a cross-account 403 on a KMS-encrypted object, check four places in this order: the caller's IAM policy for S3, the bucket policy, the caller's IAM policy for KMS, and the key policy. It is nearly always the last one.

---

## 📸 Console Walkthrough

> *Step-by-step console path with what to look for at each step.*

1. **Navigate to:** `AWS Console → S3 → General purpose buckets → your bucket → Permissions`
2. **Look for:** The `Access` finding, then `Block public access` and `Object Ownership` further down the page.
3. **Key field:** `Object Ownership` — it should say `Bucket owner enforced`. If it shows `Object writer`, ACLs are still active.
4. **Then open:** `Properties → Default encryption` and check both the KMS key and `Bucket Key: Enabled`.
5. **Common mistake here:** Disabling ACLs on a bucket that still receives legacy log deliveries relying on an ACL grant. Convert the grant to a bucket policy statement first.
6. **Confirm with CLI:**
   ```bash
   aws s3api get-bucket-ownership-controls --bucket $B
   aws s3api get-public-access-block --bucket $B
   aws s3api get-bucket-encryption --bucket $B
   ```

---

## 🔗 Related Services

| Service | Why it connects |
|---------|-----------------|
| AWS KMS | Its key policy is a second, independent gate on every SSE-KMS object |
| IAM Access Analyzer | Finds buckets that are shared outside your account or organization |
| Amazon CloudFront | Serves public content from a private bucket through Origin Access Control |
| AWS CloudTrail | Data events show who read or wrote which object |

---

*Part of the [AWS Mastery](https://github.com/naveenramasamy11/aws-mastery) series.*
