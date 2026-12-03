# Auditor Role: Access Control Validation Results

**Persona:** Auditor (`audrey.audit`), member of the `Auditors` group
**Permission set:** `SecureCloudAuditor` (4-hour session), assigned through IAM Identity Center
**Policies attached:** AWS managed `SecurityAudit` and `ViewOnlyAccess`, plus a custom inline policy that explicitly denies data access and write actions
**Tested with:** AWS CLI v2 using an IAM Identity Center (SSO) profile
**Target resource:** KMS-encrypted S3 bucket `securecloud-financial-records-842650`

## Objective

Confirm that an auditor can inspect security and compliance configuration (encryption, public access settings, versioning, logging, key details) but cannot read the sensitive records, change any configuration, or alter the audit trail. This demonstrates separation of duties: the person who reviews controls cannot modify the controls or the data being reviewed.

## Design decision: why not `ReadOnlyAccess`

The AWS managed `ReadOnlyAccess` policy includes `s3:GetObject`, which would let an auditor read the contents of the financial records. This role uses `SecurityAudit` and `ViewOnlyAccess`, which expose configuration and metadata, and adds an explicit deny on object access and KMS decryption. The explicit deny protects the data even if a managed policy later gains broader read permissions.

## How the controls are layered

| Layer | Control | What it enforces |
|---|---|---|
| Identity | IAM Identity Center, group `Auditors`, always-on MFA | Who the user is and that MFA was used at sign-in |
| Permission set | `SecurityAudit` + `ViewOnlyAccess` (read-only metadata) and an inline explicit Deny on `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`, `kms:Decrypt`, `kms:Encrypt`, `kms:GenerateDataKey` | Inspect configuration only; no data access, no writes |
| Resource | Bucket policy and KMS-encrypted objects | Data stays encrypted and protected independent of any one user |
| Logging | CloudTrail trail with log file validation | A record of every attempt, including denied ones |

## Test results

| # | Action attempted | Expected | Result | Why |
|---|---|---|---|---|
| 1 | View bucket default encryption | Allowed | **ALLOWED** | Read-only configuration access granted by `SecurityAudit` |
| 2 | View Block Public Access settings | Allowed | **ALLOWED** | Read-only configuration access |
| 3 | View bucket versioning status | Allowed | **ALLOWED** | Read-only configuration access |
| 4 | Describe CloudTrail trails | Allowed | **ALLOWED** | Read-only access to logging configuration |
| 5 | Describe the KMS key | Allowed | **ALLOWED** | Read-only key metadata (no encrypt or decrypt) |
| 6 | Read `app-data/customer-sample.csv` | Denied | **DENIED** | The permission set explicitly denies `s3:GetObject`. The CLI returned 403 Forbidden on the HeadObject check |
| 7 | Suspend bucket versioning | Denied | **DENIED** | **Implicit deny**: no identity-based policy allows the S3 versioning action |
| 8 | Stop CloudTrail logging | Denied | **DENIED** | **Implicit deny**: no identity-based policy allows the CloudTrail action |

Result: 5 of 5 permitted actions succeeded and 3 of 3 prohibited actions were blocked.

## Commands used

Variables set in PowerShell before testing:

```powershell
$BUCKET = "securecloud-financial-records-842650"
```

```powershell
# 1. Allowed
aws s3api get-bucket-encryption --bucket $BUCKET --profile auditor
# 2. Allowed
aws s3api get-public-access-block --bucket $BUCKET --profile auditor
# 3. Allowed
aws s3api get-bucket-versioning --bucket $BUCKET --profile auditor
# 4. Allowed
aws cloudtrail describe-trails --profile auditor
# 5. Allowed
aws kms describe-key --key-id alias/securecloud-data-key --profile auditor
# 6. Denied: read data
aws s3 cp "s3://$BUCKET/app-data/customer-sample.csv" .\auditor-test.csv --profile auditor
# 7. Denied: modify configuration
aws s3api put-bucket-versioning --bucket $BUCKET --versioning-configuration Status=Suspended --profile auditor
# 8. Denied: tamper with logging
aws cloudtrail stop-logging --name securecloud-trail --profile auditor
```

## Evidence

- Allowed actions (tests 1 to 5): `evidence/auditor-read-only.png`
- Denied actions (tests 6 to 8): `evidence/auditor-access-denied.png`
- Role and user in the console: `evidence/sso-session-auditor.png`
- Logged denials: `evidence/cloudtrail-denied-events.png`

Rename these to match your actual files. Account identifiers are redacted in all screenshots.

## Observations

1. **Test 6 returned a bare 403.** `aws s3 cp` first sends a HEAD request, and HEAD responses carry no error message, so the CLI reports only "Forbidden". Re-running the read with `aws s3api get-object` returns the full AccessDenied explanation and identifies the policy statement responsible. Record the full wording here if you capture it.
2. **Read access is not all-or-nothing.** The auditor can see that the bucket is encrypted, versioned, and not public, but cannot see what is inside it. That is the access an audit actually needs.
3. **Write actions were blocked without extra effort.** `SecurityAudit` and `ViewOnlyAccess` contain no write permissions, so the denials in tests 7 and 8 are implicit. An explicit deny on those actions would be a further hardening step.
4. **The auditor cannot alter the audit trail.** Stopping CloudTrail logging was denied, which protects the integrity of the evidence the auditor depends on.

## SOC 2 relevance (aligned, not audited)

| Criterion | How this test supports it |
|---|---|
| CC6.1 Logical access security | Auditor access is granted through a dedicated group and permission set, with MFA |
| CC6.3 Role-based access, least privilege, segregation of duties | Auditor can inspect but not modify or read data |
| CC7.2 Monitoring | The auditor can review logging configuration; denied attempts are recorded by CloudTrail |

## Limitations

- Single AWS account; no service control policies.
- Tests were run once, manually, from one workstation.
- Write actions are denied implicitly rather than by an explicit deny statement.

---

## Short version for the README

Copy this section into `README.md`.

### Auditor role validation

| Action | Expected | Result |
|---|---|---|
| Inspect bucket encryption, public access, versioning | Allowed | Allowed |
| Inspect CloudTrail and KMS key configuration | Allowed | Allowed |
| Read sensitive object data | Denied | Denied (explicit deny) |
| Change bucket versioning | Denied | Denied (implicit deny) |
| Stop CloudTrail logging | Denied | Denied (implicit deny) |

Full details are in [documentation/auditor-test-results.md](documentation/auditor-test-results.md).
