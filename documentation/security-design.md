# Security Design: AWS Identity and Access Governance for SecureCloud Financial Services

## 1. Scenario

SecureCloud Financial Services is a fictional company that stores customer and payroll records in AWS. Four job functions need access to the AWS environment:

| Job function | Group | Needs to do |
|---|---|---|
| Cloud Administrator | `CloudAdministrators` | Administer the cloud environment |
| Security Engineer | `SecurityEngineers` | Monitor and manage security tooling and logs |
| Developer | `Developers` | Work with the data the fictional application needs |
| Auditor | `Auditors` | Inspect security and compliance configuration |

## 2. Business problem

The company must give each team only the access its job requires, prove that to an auditor, and protect sensitive financial records. Without a deliberate design, cloud access tends to grow broad, shared, and undocumented, which is the situation SOC 2 logical access criteria are meant to prevent.

## 3. Access risks addressed

| Risk | Control |
|---|---|
| Developers read data outside their application | Permission set limited to the `app-data/` prefix; the `restricted/` folder is not granted |
| Auditors change what they are reviewing, or read the sensitive records | Read-only metadata policies plus an explicit deny on data access and writes |
| Privileged accounts protected only by a password | Always-on MFA for every Identity Center user |
| Sensitive data stored or uploaded without encryption | SSE-KMS with a customer managed key; bucket policy rejects non-KMS uploads |
| Data sent over unencrypted connections | Bucket policy denies requests that do not use TLS |
| Destructive or log-tampering actions by non-administrators | Explicit deny on bucket deletion, key deletion, and CloudTrail changes in the Developer role; explicit deny on CloudTrail changes in the Security Engineer role |
| No record of who attempted what | CloudTrail logging with log file validation |

## 4. Architecture overview

Users sign in through the IAM Identity Center access portal and are authenticated with a password plus a one-time code from an authenticator app. Each user belongs to one group, and each group is assigned one permission set for the AWS account. IAM Identity Center creates a matching IAM role in the account for each permission set. The sensitive data lives in a versioned S3 bucket encrypted with a KMS customer managed key. CloudTrail records account activity to a separate log bucket.

```
Users -> Groups -> Permission sets -> IAM roles in the account -> S3 bucket + KMS key
                                                                      |
                                                  CloudTrail records every action
```

Region: US East (N. Virginia). IAM Identity Center is a single-Region organization instance.

## 5. Role-to-access matrix

| Permission set | Policies | Session | Can | Cannot |
|---|---|---|---|---|
| `SecureCloudAdministrator` | `AdministratorAccess` | 1 hour | Administer the account | Bypass the bucket policy's encryption rule |
| `SecureCloudSecurityEngineer` | `SecurityAudit` + inline policy with specific read and triage actions for CloudTrail, GuardDuty, Security Hub, Config, Access Analyzer, and an explicit deny on trail changes and data access | 1 hour | Review logs, detections, and configuration | Read data, create IAM users, change bucket settings, stop or modify the audit trail |
| `SecureCloudDeveloper` | Inline policy: list and read/write `app-data/`, use the KMS key, explicit deny on destructive actions | 4 hours | Work with approved application data | Read `restricted/`, list the bucket root, delete the bucket, stop logging |
| `SecureCloudAuditor` | `SecurityAudit` + `ViewOnlyAccess` + inline explicit deny on data and write actions | 4 hours | Inspect configuration and logging | Read objects, modify resources |

Policy files are in the `policies` folder.

## 6. Design decisions

1. **Groups, not individual users, receive access.** Assignments are made to groups, which makes access reviewable and removable in one place.
2. **Permission sets instead of long-lived IAM users.** Sessions are temporary credentials, so there are no standing access keys to leak.
3. **The Auditor does not use `ReadOnlyAccess`.** That managed policy includes `s3:GetObject`, so auditors could read the sensitive records. `SecurityAudit` plus `ViewOnlyAccess` exposes configuration only, and an explicit deny protects the data even if a managed policy later gains broader permissions.
4. **MFA is enforced in Identity Center, not with the `aws:MultiFactorAuthPresent` condition.** MFA happens at sign-in to Identity Center, so the session is not reliably tagged with that condition key. The setting used is "every time they sign in" with required device registration.
5. **Encryption is enforced on the resource.** The bucket policy rejects any upload that is not SSE-KMS with the approved key, even from an administrator. Default bucket encryption alone would encrypt silently but would not stop a user from choosing a different encryption setting.
6. **Short sessions for privileged roles.** Administrator and Security Engineer sessions last one hour to limit the window if credentials are stolen.
7. **Administrator access is an exception with compensating controls.** `AdministratorAccess` conflicts with strict least privilege, so it is paired with MFA, a short session, group assignment, and logging.
8. **KMS key policy left at the default.** The default policy lets IAM policies govern key use, which keeps the lab simple. A tighter key policy naming the roles is a hardening step.
9. **CloudTrail created with the full workflow.** The simplified quick-create path does not expose the log file validation setting, which provides integrity evidence.
10. **Security Engineer role hardened after testing (v2).** The first version used service-level wildcards, and `cloudtrail:*` included stopping or deleting the audit trail. The policy was replaced with specific read and triage actions plus an explicit deny on trail changes and data access, and the role was re-tested. The before and after results are in `security-engineer-test-results.md`.
11. **Data events limited to the sensitive bucket.** Object-level logging was added with a custom selector that matches only the financial records bucket, because logging every bucket would add volume and cost without adding evidence.
12. **A first access review was performed and documented** in `access-review.md`, covering group membership, assignments, and open items.

## 7. Data protection

- Bucket: versioning on, Block Public Access on, default encryption SSE-KMS with a bucket key.
- KMS key: customer managed, symmetric, automatic yearly rotation.
- Bucket policy: denies non-KMS uploads, uploads using a different key, and any request not using TLS.
- Data layout: `app-data/` (approved for developers) and `restricted/` (not granted to developers).

## 8. Logging and monitoring

A multi-Region CloudTrail trail records management events with log file validation. Denied management actions appear in Event history with `AccessDenied`. In hardening v2, CloudTrail data events were enabled for the sensitive bucket only (using a custom selector, so the log bucket and other buckets are not logged). Object-level reads and denied reads are recorded in the trail's log bucket. Data events do not appear in Event history. CloudWatch alerting is not configured in this lab.

## 9. Testing approach

Controls were validated by attempting actions that should succeed and actions that should fail, using the AWS CLI with a separate SSO profile for each persona. In total, 26 distinct tests were designed: 9 Developer, 8 Auditor, 7 Security Engineer, and 2 Administrator. The Security Engineer role was tested twice: six tests were run before hardening, and all seven (the original six plus an attempt to stop logging) were run after the policy was narrowed, which makes 32 test runs in total. Every permitted action succeeded and every prohibited action was blocked. Detailed results are in the four `*-test-results.md` files.

Denials fell into three types, and the error text identifies which control fired:

| Denial type | What it means |
|---|---|
| Explicit deny in a resource-based policy | The bucket policy blocked the request |
| Explicit deny in an identity-based policy | A Deny statement in the permission set blocked it |
| No identity-based policy allows the action | Implicit deny: nothing granted the permission |

## 10. Limitations

- Single AWS account; no service control policies or separate production account.
- Standing administrator access with no approval workflow.
- Administrators can still stop or delete the trail, because only an organization-level control (a service control policy) can prevent that. The Security Engineer role originally held `cloudtrail:*` with the same weakness, and it was narrowed and re-tested after the first round of testing.
- An administrator can edit or remove the bucket policy, so the encryption rule is not tamper-proof against a compromised administrator.
- CloudTrail logs are not encrypted with KMS, and no alerting is configured on denied or privileged actions.
- Identity Center uses its built-in directory, not an external identity provider.
- One IAM user created during setup was retained as an emergency login and was not hardened further in this exercise (its MFA and access-key status were not reviewed). The root user's MFA and access keys were checked. Both are standing credentials outside Identity Center, which bypass its session limits and should be minimized and monitored.
- Tests were run once, manually, from one workstation.

## 11. Recommendations for a real environment

1. Separate production and workload accounts and manage them with AWS Organizations.
2. Add service control policies that prevent disabling CloudTrail, deleting the key, or removing the bucket policy.
3. Use just-in-time administrator access with approval and automatic expiry.
4. Replace service-level wildcards in the Security Engineer role with the specific actions the team uses. (Implemented in hardening v2 and re-tested; keep reviewing the action list on a schedule.)
5. Connect Identity Center to the company identity provider and automate joiner/mover/leaver changes.
6. Encrypt CloudTrail logs and alert on denied and privileged actions. (Data events for the sensitive bucket were enabled in hardening v2.)
7. Define the infrastructure as code so the design is repeatable and reviewable.
8. Perform periodic access reviews of group membership. (A first review is documented in `access-review.md`; a real program would repeat it on a schedule and include the retained emergency IAM user.)
