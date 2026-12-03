# Cloud Administrator Role: Access Control Validation Results

**Persona:** Cloud Administrator (`alex.admin`), member of the `CloudAdministrators` group
**Permission set:** `SecureCloudAdministrator` (1-hour session), assigned through IAM Identity Center
**Policy attached:** AWS managed `AdministratorAccess`
**Tested with:** AWS CLI v2 using an IAM Identity Center (SSO) profile
**Target resource:** KMS-encrypted S3 bucket `securecloud-financial-records-842650`

## Objective

Confirm that the administrator role can perform administrative changes, and demonstrate that even the most privileged role remains bound by resource-level data protection controls. The point of the test is that broad permissions do not automatically mean unrestricted handling of sensitive data.

## Design decision: how privileged access is justified

`AdministratorAccess` is the broadest permission set in this design, and it conflicts with strict least privilege, so it is treated as an exception with compensating controls:

| Compensating control | Purpose |
|---|---|
| Always-on MFA at sign-in | Protects the most powerful identity |
| 1-hour session duration | Limits the window in which stolen credentials can be used |
| Assignment to a dedicated group (`CloudAdministrators`) | Access is granted and reviewed through group membership, not to individuals |
| CloudTrail logging | Every administrative action is recorded |
| Bucket policy applying to all principals | Data protection rules (KMS encryption, TLS) hold even for administrators |

## Test results

| # | Action attempted | Expected | Result | Why |
|---|---|---|---|---|
| 1 | Add a tag to the bucket (administrative configuration change) | Allowed | **ALLOWED** | `AdministratorAccess` permits configuration changes. The tag was confirmed by reading it back |
| 2 | Upload an object with no KMS encryption | Denied | **DENIED** | **Explicit deny in a resource-based policy**: the bucket policy requires SSE-KMS and applies to every principal, including the administrator |

Result: 1 of 1 permitted action succeeded and 1 of 1 prohibited action was blocked.

## Commands used

Variables set in PowerShell before testing:

```powershell
$BUCKET = "securecloud-financial-records-842650"
```

```powershell
# 1. Allowed: administrative change
aws s3api put-bucket-tagging --bucket $BUCKET --tagging "TagSet=[{Key=env,Value=lab}]" --profile admin
# Verification of the change
aws s3api get-bucket-tagging --bucket $BUCKET --profile admin
# 2. Denied: upload with no encryption header
aws s3 cp hello.txt "s3://$BUCKET/app-data/admin-plain.txt" --profile admin
```

## Evidence

- Allowed change and tag read-back: `evidence/admin-access-success.png`
- Denied upload (explicit deny in a resource-based policy): `evidence/admin-access-denied.png`
- Role and user in the console: `evidence/sso-session-admin.png`
- Logged actions: `evidence/cloudtrail-denied-events.png`

Rename these to match your actual files. Account identifiers are redacted in all screenshots.

## Observations

1. **The denial named the policy type.** The error stated that the upload was blocked by an explicit deny in a resource-based policy, and an explicit deny overrides any allow, so `AdministratorAccess` could not override it.
2. **Resource controls and identity controls work together.** The permission set decides what a person may attempt. The bucket policy decides what can happen to the data regardless of who attempts it.
3. **An administrator can still weaken the control.** `AdministratorAccess` includes the ability to edit or remove the bucket policy itself. The control is strong against accidental or careless uploads, but it is not tamper-proof against a malicious or compromised administrator.
4. **Destructive actions were intentionally not tested.** Deleting the bucket or key as an administrator would succeed, so those tests were skipped to protect the lab environment.

## Recommendations for a real environment

- Grant administrator access just in time, with an approval process and automatic expiry, instead of standing access.
- Use a separate account for production workloads and restrict who can administer it.
- Add service control policies that prevent anyone, including administrators, from disabling CloudTrail, deleting the encryption key, or removing the bucket policy.
- Review administrator group membership on a regular schedule and keep the group small.
- Keep the root user locked down with MFA and use it only when AWS requires it.

## SOC 2 relevance (aligned, not audited)

| Criterion | How this test supports it |
|---|---|
| CC6.1 Logical access security | Privileged access requires MFA and is granted through a dedicated group |
| CC6.2 / CC6.3 Access provisioning and least privilege | Broad access is treated as an exception with documented compensating controls |
| CC6.1 Protection of data | Encryption requirements are enforced at the resource, even against administrators |
| CC7.2 Monitoring | Administrative activity is recorded by CloudTrail |

## Limitations

- Single AWS account; no service control policies.
- Tests were run once, manually, from one workstation.
- Administrator access is standing access for the lab and is not time-boxed by an approval workflow.

---

## Short version for the README

Copy this section into `README.md`.

### Cloud Administrator role validation

| Action | Expected | Result |
|---|---|---|
| Make an administrative configuration change | Allowed | Allowed |
| Upload data without KMS encryption | Denied | Denied (explicit deny, bucket policy) |

Full details are in [documentation/admin-test-results.md](documentation/admin-test-results.md).
