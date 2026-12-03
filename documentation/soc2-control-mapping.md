# SOC 2 Control Mapping

This is a learning project. The mapping shows which SOC 2 Trust Services Criteria each control is designed to support. It is not an audit, and the environment is not SOC 2 compliant or attested.

Scope: logical access and related security criteria (Common Criteria, CC6 and CC7) for a single AWS account.

## Mapping

| Criterion | What it addresses | Control implemented | Evidence |
|---|---|---|---|
| CC6.1 | Logical access security and protection of information assets | IAM Identity Center with group-based access; always-on MFA; SSE-KMS encryption with a customer managed key and annual rotation; versioned bucket | `mfa-configuration.png`, `kms-key-rotation.png`, `s3-bucket-default-encryption.png`, `s3-object-encryption-app-data.png`, `s3-object-encryption-restricted.png` |
| CC6.2 | Registering and authorizing users before access is granted | Users created individually, placed in groups, and granted access only through group assignments; MFA registered at first sign-in | `group-assignments.png`, `sso-roles.png` |
| CC6.3 | Role-based access, least privilege, and segregation of duties | Four permission sets matched to job functions; Developer limited to one prefix; Auditor can inspect but not modify or read data; Security Engineer separated from data and identity administration | `permission-sets.png`, `developer-access-success.png`, `developer-access-denied-1.png`, `auditor-read-only.png`, `auditor-access-denied.png`, `security-engineer-access-denied.png`, `security-engineer-access-denied-v2.png` |
| CC6.6 | Protection against threats from outside the system boundary | S3 Block Public Access enabled on the sensitive bucket | `s3-block-public-access.png` |
| CC6.7 | Restricting and protecting information in transit | Bucket policy denies requests that do not use TLS; uploads must be SSE-KMS | Bucket policy in `policies/s3-encryption-policy.json`; `developer-access-denied-1.png` |
| CC7.2 | Monitoring for anomalies and security events | CloudTrail trail with log file validation records management events, including denied attempts | `cloudtrail-trail.png`, `cloudtrail-denied-events.png` |

## Test traceability

| Control | Test | Result | Documented in |
|---|---|---|---|
| Least privilege (Developer) | Read `restricted/` and list bucket root | Denied (implicit) | `developer-test-results.md`, tests 6 and 7 |
| Encryption enforcement | Upload with AES256 or no encryption | Denied (bucket policy) | `developer-test-results.md`, tests 4 and 5 |
| Encryption enforcement applies to administrators | Administrator uploads with no encryption | Denied (bucket policy) | `admin-test-results.md`, test 2 |
| Protection of logging | Developer stops CloudTrail | Denied (explicit) | `developer-test-results.md`, test 9 |
| Segregation of duties (Auditor) | Read data; suspend versioning; stop logging | Denied | `auditor-test-results.md`, tests 6 to 8 |
| Separation of security operations and identity administration | Security Engineer creates an IAM user | Denied (implicit) | `security-engineer-test-results.md`, test 4 |
| Protection of the audit trail from a monitoring role (CC7.2) | Security Engineer stops CloudTrail after hardening | Denied (explicit); not safe to test before hardening | `security-engineer-test-results.md`, test 7 |

## Gaps not covered by this project

A real SOC 2 program would also need evidence for items this lab does not address:

- Periodic user access reviews and documented approval of access requests
- Timely removal of access when someone leaves or changes roles (deprovisioning)
- Change management for policies and infrastructure
- Alerting and incident response on suspicious or denied activity
- Monitoring of root and administrator activity
- Policies, training, and vendor management, which are outside the technical scope here
