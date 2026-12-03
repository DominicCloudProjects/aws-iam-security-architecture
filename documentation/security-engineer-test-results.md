# Security Engineer Role: Access Control Validation Results

**Persona:** Security Engineer (`sam.security`), member of the `SecurityEngineers` group
**Permission set:** `SecureCloudSecurityEngineer` (1-hour session), assigned through IAM Identity Center
**Tested with:** AWS CLI v2 using an IAM Identity Center (SSO) profile
**Target resource:** KMS-encrypted S3 bucket `securecloud-financial-records-842650`

This role was tested twice. Version 1 is the initial design. Version 2 is the hardened design after the testing exposed a limitation.

| Version | Policies attached |
|---|---|
| v1 (initial) | AWS managed `SecurityAudit` plus an inline policy allowing `cloudtrail:*`, `guardduty:*`, `securityhub:*`, `config:*`, and `access-analyzer:*` |
| v2 (hardened) | AWS managed `SecurityAudit` plus an inline policy with specific read and triage actions, and an explicit Deny on stopping or modifying the audit trail and on reading data |

Policy files: `policies/security-engineer-policy-v1.json` and `policies/security-engineer-policy.json`.

## Objective

Confirm that a security engineer can monitor and manage security tooling (logging, threat detection, configuration review) without being able to read the sensitive business data, administer identities, change the data store's configuration, or tamper with the audit trail they depend on.

## Why a second version was needed

The v1 policy used service-level wildcards. `cloudtrail:*` includes `StopLogging`, `DeleteTrail`, and `UpdateTrail`, which means a security engineer could switch off the audit trail. That action was deliberately not tested in v1, because it would have succeeded and stopped logging in the lab. The risk was recorded as a limitation, and v2 removes it.

## How the controls are layered

| Layer | Control | What it enforces |
|---|---|---|
| Identity | IAM Identity Center, group `SecurityEngineers`, always-on MFA | Who the user is and that MFA was used at sign-in |
| Permission set (v2) | `SecurityAudit` plus specific read and triage actions; explicit Deny on trail changes and data access | Security tooling access with no data access and no ability to alter the audit trail |
| Resource | KMS-encrypted bucket with a bucket policy | Data stays protected independent of any one user |
| Logging | CloudTrail trail with log file validation | A record of every attempt, including denied ones |

## Test results: before and after hardening

| # | Action attempted | Expected | v1 result | v2 result (hardened) |
|---|---|---|---|---|
| 1 | Look up recent CloudTrail events | Allowed | ALLOWED | **ALLOWED** |
| 2 | List GuardDuty detectors | Allowed | ALLOWED | **ALLOWED** |
| 3 | Inspect bucket encryption settings | Allowed | ALLOWED | **ALLOWED** |
| 4 | Create an IAM user | Denied | DENIED (implicit) | **DENIED** (implicit: no identity-based policy allows `iam:CreateUser`) |
| 5 | Read `app-data/customer-sample.csv` | Denied | DENIED (implicit) | **DENIED** (explicit deny in an identity-based policy) |
| 6 | Suspend bucket versioning | Denied | DENIED (implicit) | **DENIED** (implicit: no identity-based policy allows `s3:PutBucketVersioning`) |
| 7 | Stop CloudTrail logging | Denied | Not tested (would have succeeded) | **DENIED** (explicit deny in an identity-based policy) |

Result (v2): 3 of 3 permitted actions succeeded and 4 of 4 prohibited actions were blocked.

What changed: the data read moved from an implicit deny to an explicit one, and the audit trail went from unprotected to protected.

## Commands used

Variables set in PowerShell before testing:

```powershell
$BUCKET = "securecloud-financial-records-842650"
```

```powershell
# Allowed
aws cloudtrail lookup-events --max-results 5 --profile sec
aws guardduty list-detectors --profile sec
aws s3api get-bucket-encryption --bucket $BUCKET --profile sec
# Denied
aws iam create-user --user-name testuser --profile sec
aws s3api get-object --bucket $BUCKET --key app-data/customer-sample.csv sec-test.csv --profile sec
aws s3api put-bucket-versioning --bucket $BUCKET --versioning-configuration Status=Suspended --profile sec
# Denied after hardening (would have succeeded in v1)
aws cloudtrail stop-logging --name securecloud-trail --profile sec
```

## Evidence

- v1 allowed actions: `evidence/security-engineer-access-success.png`
- v1 denied actions: `evidence/security-engineer-access-denied.png`
- v2 allowed actions: `evidence/security-engineer-access-success-v2.png`
- v2 denied actions, including `stop-logging`: `evidence/security-engineer-access-denied-v2.png`
- Role and user in the console: `evidence/sso-session-security-engineer.png`

Rename these to match your actual files. Account identifiers are redacted in all screenshots.

## Observations

1. **The first design had a gap that only careful review found.** Every v1 test behaved as designed, yet the role could still turn off the audit trail. Passing tests do not prove that nothing dangerous is allowed, so the permissions themselves must be reviewed as well.
2. **Wildcards hide power.** A single `cloudtrail:*` line quietly included the actions that matter most for the integrity of evidence.
3. **Explicit denies add a safety margin.** In v1 the data read was blocked only because nothing granted it. In v2 it is blocked by an explicit deny, which still holds if a broader policy is attached later.
4. **Security operations stay separate from identity administration.** The engineer cannot create an IAM user, which keeps the person who monitors the environment from changing who has access to it.
5. **A safe way to test a risky control.** The `stop-logging` test was only run after the explicit deny was in place, with a documented step to restart logging if the test unexpectedly succeeded.

## Remaining recommendations for a real environment

- Add a service control policy so that no one in the account, including administrators, can stop or delete the organization trail.
- Review the role's actions on a schedule and require justification for any new permission.
- Alert on attempts to stop logging, whether they succeed or are denied.

## SOC 2 relevance (aligned, not audited)

| Criterion | How this test supports it |
|---|---|
| CC6.1 Logical access security | Access granted through a dedicated group and permission set, with MFA |
| CC6.3 Role-based access, least privilege, segregation of duties | Security operations are separated from data access and identity administration; wildcard permissions were narrowed |
| CC7.2 Monitoring | The role can review logs and detections; the audit trail it relies on is protected from this role; denied attempts are recorded by CloudTrail |

## Limitations

- Single AWS account; no service control policies.
- Tests were run once per version, manually, from one workstation.
- Administrators can still stop the trail; only an organization-level control would prevent that.

---

## Short version for the README

Copy this section into `README.md`.

### Security Engineer role validation (hardened)

| Action | Expected | Result |
|---|---|---|
| Review CloudTrail events and GuardDuty | Allowed | Allowed |
| Inspect bucket encryption configuration | Allowed | Allowed |
| Create an IAM user | Denied | Denied (implicit deny) |
| Read sensitive object data | Denied | Denied (explicit deny) |
| Change bucket versioning | Denied | Denied (implicit deny) |
| Stop CloudTrail logging | Denied | Denied (explicit deny), previously allowed by design in v1 |

Full details are in [documentation/security-engineer-test-results.md](documentation/security-engineer-test-results.md).
