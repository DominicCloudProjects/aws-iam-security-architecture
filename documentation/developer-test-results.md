# Developer Role: Access Control Validation Results

**Persona:** Developer (`dana.dev`), member of the `Developers` group
**Permission set:** `SecureCloudDeveloper` (4-hour session), assigned through IAM Identity Center
**Tested with:** AWS CLI v2 using an IAM Identity Center (SSO) profile
**Target resource:** KMS-encrypted S3 bucket `securecloud-financial-records-842650`

## Objective

Confirm that a developer can do the work the fictional application requires (read and write approved data, encrypted with the company KMS key) and cannot reach data outside the application, bypass the encryption requirement, delete the bucket, or tamper with audit logging.

## How the controls are layered

| Layer | Control | What it enforces |
|---|---|---|
| Identity | IAM Identity Center, group `Developers`, always-on MFA | Who the user is and that MFA was used at sign-in |
| Permission set (identity-based policy) | Allow `app-data/` read/write and KMS key use; explicit Deny on destructive actions | What the developer role may do |
| Bucket policy (resource-based policy) | Deny uploads that are not SSE-KMS with the approved key; deny non-TLS traffic | What any principal may do to the bucket's data |
| Logging | CloudTrail trail with log file validation | A record of every attempt, including denied ones |

## Test results

| # | Action attempted | Expected | Result | Why |
|---|---|---|---|---|
| 1 | List the approved `app-data/` folder | Allowed | **ALLOWED** | Identity policy allows `s3:ListBucket` for the `app-data/` prefix only |
| 2 | Download `app-data/customer-sample.csv` | Allowed | **ALLOWED** | Identity policy allows `s3:GetObject` on `app-data/*`; KMS key use is granted |
| 3 | Upload a file to `app-data/` with SSE-KMS and the approved key | Allowed | **ALLOWED** | Meets the bucket policy encryption requirement; object stored as `aws:kms` |
| 4 | Upload a file with SSE-S3 (AES256) | Denied | **DENIED** | Explicit deny in the **resource-based policy** (bucket policy requires `aws:kms`) |
| 5 | Upload a file with no encryption header | Denied | **DENIED** | Explicit deny in the **resource-based policy** |
| 6 | Read `restricted/payroll-sample.csv` | Denied | **DENIED** | **Implicit deny**: no identity-based policy allows access outside `app-data/` |
| 7 | List the bucket root | Denied | **DENIED** | **Implicit deny**: listing is allowed only under the `app-data/` prefix |
| 8 | Delete the bucket | Denied | **DENIED** | **Explicit deny** in the identity-based policy (`s3:DeleteBucket`) |
| 9 | Stop CloudTrail logging | Denied | **DENIED** | **Explicit deny** in the identity-based policy (`cloudtrail:StopLogging`) |

Result: 3 of 3 permitted actions succeeded and 6 of 6 prohibited actions were blocked.

## Commands used

Variables set in PowerShell before testing (placeholders shown; real values are not published):

```powershell
$BUCKET = "securecloud-financial-records-842650"
$KEY_ARN = "arn:aws:kms:us-east-1:<ACCOUNT_ID>:key/<KEY_ID>"
```

```powershell
# 1. Allowed
aws s3 ls "s3://$BUCKET/app-data/" --profile dev
# 2. Allowed
aws s3 cp "s3://$BUCKET/app-data/customer-sample.csv" .\downloaded.csv --profile dev
# 3. Allowed
aws s3 cp hello.txt "s3://$BUCKET/app-data/hello.txt" --sse aws:kms --sse-kms-key-id $KEY_ARN --profile dev
# 4. Denied: wrong encryption type
aws s3 cp hello.txt "s3://$BUCKET/app-data/aes.txt" --sse AES256 --profile dev
# 5. Denied: no encryption header
aws s3 cp hello.txt "s3://$BUCKET/app-data/plain.txt" --profile dev
# 6. Denied: restricted data
aws s3api get-object --bucket $BUCKET --key restricted/payroll-sample.csv payroll.csv --profile dev
# 7. Denied: list bucket root
aws s3 ls "s3://$BUCKET/" --profile dev
# 8. Denied: delete bucket
aws s3api delete-bucket --bucket $BUCKET --profile dev
# 9. Denied: disable logging
aws cloudtrail stop-logging --name securecloud-trail --profile dev
```

## Evidence

- Allowed actions (tests 1 to 3): `evidence/developer-access-success.png`
- Denied actions (tests 4 to 9): `evidence/developer-access-denied-1.png`, `evidence/developer-access-denied-2.png` (rename to match your actual files)
- Object encryption: `evidence/s3-object-encryption-app-data.png`
- Logged denials: `evidence/cloudtrail-denied-events.png`

Account identifiers are redacted in all screenshots.

## Observations

1. **Three kinds of denial appeared.** The error text identifies which control blocked the request: a resource-based policy (the bucket policy), an explicit deny in an identity-based policy (the permission set), or an implicit deny (no policy allowed the action). Knowing which one fired makes troubleshooting and audit explanations faster.
2. **Test 6 first returned a bare 403 Forbidden.** `aws s3 cp` checks the object with a HEAD request, and HEAD responses carry no error message. Re-running the read with `aws s3api get-object` returned the full AccessDenied explanation.
3. **The console and the CLI told different stories.** The Developer role was also denied reading account information (name and color) in the console's account menu, because those permissions were never granted. This is least privilege showing up in the user experience.
4. **Encryption is enforced twice.** Default bucket encryption would have encrypted the unencrypted upload, yet the bucket policy still rejected it, because policy conditions evaluate the request headers before default encryption applies.

## SOC 2 relevance (aligned, not audited)

| Criterion | How this test supports it |
|---|---|
| CC6.1 Logical access security | Access limited by identity, group, and permission set; data encrypted with KMS |
| CC6.3 Role-based access and least privilege | Developer reaches only the approved prefix and cannot perform destructive actions |
| CC6.7 / CC6.1 Protection of data | Non-KMS uploads and non-TLS requests are rejected by the bucket policy |
| CC7.2 Monitoring | Denied attempts are recorded by CloudTrail |

## Limitations

- Single AWS account; no service control policies.
- Tests were run once, manually, from one workstation.
- CloudTrail logs are not encrypted with KMS in this lab.

---

## Short version for the README

Copy this section into `README.md`.

### Developer role validation

| Action | Expected | Result |
|---|---|---|
| Read approved data (`app-data/`) | Allowed | Allowed |
| Upload with SSE-KMS and the approved key | Allowed | Allowed |
| Upload with SSE-S3 or no encryption | Denied | Denied (bucket policy) |
| Read the `restricted/` folder | Denied | Denied (implicit deny) |
| List the bucket root | Denied | Denied (implicit deny) |
| Delete the bucket | Denied | Denied (explicit deny) |
| Stop CloudTrail logging | Denied | Denied (explicit deny) |

Full details are in [documentation/developer-test-results.md](documentation/developer-test-results.md).
