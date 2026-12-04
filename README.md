# AWS Identity and Access Governance Architecture

Designed and implemented an AWS identity and access governance architecture using IAM Identity Center, role-based permission sets, least-privilege policies, MFA, and encryption controls to support SOC 2-aligned logical access requirements.

**Author:** Dominic Isley | AWS Certified Cloud Practitioner | BCR Cyber SOC Operations Analyst I
**GitHub:** [DominicCloudProjects](https://github.com/DominicCloudProjects)

## About this project

This is a hands-on cloud security architecture lab. I played the cloud security architect for a fictional company, designed the access model, built it in AWS, and then tried to break it. Every control is backed by a test that attempts something that should fail, with the result and screenshot recorded.

It is a learning project aligned with SOC 2 logical access criteria. It is not an audited environment and is not SOC 2 compliant.

![Architecture diagram](architecture/iam-architecture.png)

---

## 1. The scenario

**SecureCloud Financial Services** is a fictional company that keeps customer and payroll records in AWS. Four job functions need access:

| Job function | Group |
|---|---|
| Cloud Administrator | `CloudAdministrators` |
| Security Engineer | `SecurityEngineers` |
| Developer | `Developers` |
| Auditor | `Auditors` |

## 2. The business problem

The company must give each team only the access its job requires, prove that to an auditor, and protect sensitive financial records. Without a deliberate design, cloud access tends to grow broad, shared, and undocumented, which is exactly what SOC 2 logical access criteria are meant to prevent.

## 3. The access risk

| Risk | Control |
|---|---|
| Developers read data outside their application | Permission set limited to one prefix |
| Auditors change, or read, what they are reviewing | Read-only metadata policies plus an explicit deny on data and writes |
| Privileged accounts protected only by a password | Always-on MFA for every user |
| Sensitive data uploaded without encryption | Bucket policy rejects anything not SSE-KMS with the approved key |
| Data sent over unencrypted connections | Bucket policy denies non-TLS requests |
| Destructive or log-tampering actions by non-administrators | Explicit denies in the Developer and Security Engineer roles |
| No record of who attempted what | CloudTrail with log file validation and S3 data events |

## 4. What I built

- **IAM Identity Center** (us-east-1) with four groups mapped to four permission sets, using temporary credentials and short sessions, and always-on MFA with an authenticator app.
- **Four permission sets** matched to job functions (see the matrix below). Policy files are in [`policies/`](policies).
- **A KMS-encrypted, versioned S3 bucket** with Block Public Access on, a customer managed key with annual rotation, and sample records split into `app-data/` and `restricted/`.
- **A bucket policy** that denies uploads that are not SSE-KMS with the approved key, and denies any request not using TLS. It applies to every principal, including administrators.
- **CloudTrail** with log file validation, plus data events for the sensitive bucket only.
- **A hardening round** after the first tests, and a documented access review.

| Role | Policies | Session | Can | Cannot |
|---|---|---|---|---|
| Cloud Administrator | `AdministratorAccess` | 1 h | Administer the account | Bypass the bucket policy's encryption rule |
| Security Engineer | `SecurityAudit` + narrowed inline policy with explicit denies | 1 h | Review logs, detections, configuration | Read data, create IAM users, stop or change the audit trail |
| Developer | Inline policy for `app-data/` and the KMS key, plus explicit denies | 4 h | Read and write approved data (SSE-KMS only) | Read `restricted/`, list the bucket root, delete the bucket, stop logging |
| Auditor | `SecurityAudit` + `ViewOnlyAccess` + explicit deny on data and writes | 4 h | Inspect configuration and logging | Read objects, modify resources |

## 5. The evidence

I ran **26 distinct allow/deny tests** (9 Developer, 8 Auditor, 7 Security Engineer, 2 Cloud Administrator) using the AWS CLI with a separate SSO profile for each role. After the first round, I hardened the Security Engineer role and re-ran its six original tests along with one new test, so there were **32 test runs** in total. Every permitted action succeeded and every prohibited action was blocked.

**Developer (9 tests)**

| # | Action | Expected | Result |
|---|---|---|---|
| 1 | List the approved folder `app-data/` | Allowed | Allowed |
| 2 | Read `app-data/customer-sample.csv` | Allowed | Allowed |
| 3 | Upload with SSE-KMS and the approved key | Allowed | Allowed |
| 4 | Upload with SSE-S3 (AES256) | Denied | Denied (bucket policy) |
| 5 | Upload with no encryption header | Denied | Denied (bucket policy) |
| 6 | Read `restricted/payroll-sample.csv` | Denied | Denied (implicit deny) |
| 7 | List the bucket root | Denied | Denied (implicit deny) |
| 8 | Delete the bucket | Denied | Denied (explicit deny) |
| 9 | Stop CloudTrail logging | Denied | Denied (explicit deny) |

**Auditor (8 tests)**

| # | Action | Expected | Result |
|---|---|---|---|
| 1 | View bucket default encryption | Allowed | Allowed |
| 2 | View Block Public Access settings | Allowed | Allowed |
| 3 | View bucket versioning status | Allowed | Allowed |
| 4 | Describe CloudTrail trails | Allowed | Allowed |
| 5 | Describe the KMS key | Allowed | Allowed |
| 6 | Read an object (`app-data/customer-sample.csv`) | Denied | Denied (403 Forbidden; the permission set explicitly denies object reads) |
| 7 | Suspend bucket versioning | Denied | Denied (implicit deny) |
| 8 | Stop CloudTrail logging | Denied | Denied (implicit deny) |

**Security Engineer (7 tests, hardened version)**

Tests 1 to 6 were also run before hardening with the same results, except that test 5 was an implicit deny at that point. Test 7 was not run before hardening, because the original policy would have allowed it.

| # | Action | Expected | Result |
|---|---|---|---|
| 1 | Look up recent CloudTrail events | Allowed | Allowed |
| 2 | List GuardDuty detectors | Allowed | Allowed |
| 3 | Inspect bucket encryption settings | Allowed | Allowed |
| 4 | Create an IAM user | Denied | Denied (implicit deny) |
| 5 | Read `app-data/customer-sample.csv` | Denied | Denied (explicit deny after hardening) |
| 6 | Suspend bucket versioning | Denied | Denied (implicit deny) |
| 7 | Stop CloudTrail logging | Denied | Denied (explicit deny); the original policy allowed this |

**Cloud Administrator (2 tests)**

| # | Action | Expected | Result |
|---|---|---|---|
| 1 | Make an administrative configuration change (tag the bucket) | Allowed | Allowed |
| 2 | Upload data without KMS encryption | Denied | Denied (explicit deny in the bucket policy) |

**What the denials showed.** The error text identifies which control fired, and all three types appeared: a resource-based policy (the bucket policy), an explicit deny in a permission set, and an implicit deny where no policy allowed the action. CloudTrail recorded the denied attempts as `AccessDenied`.

Screenshots are in [`evidence/`](evidence), with account identifiers redacted. Detailed results per role:

- [Developer](documentation/developer-test-results.md)
- [Auditor](documentation/auditor-test-results.md)
- [Security Engineer](documentation/security-engineer-test-results.md)
- [Cloud Administrator](documentation/admin-test-results.md)

## 6. My recommendation

For a real environment I would keep the group-based model, short sessions, and the resource-level encryption controls, and add the following:

1. Separate production and workload accounts, with service control policies that prevent anyone, including administrators, from stopping CloudTrail, deleting the encryption key, or removing the bucket policy.
2. Just-in-time, approved, time-limited administrator access in place of standing access.
3. An external identity provider with automated joiner, mover, and leaver changes.
4. Encrypted CloudTrail logs and alerts on denied and privileged actions.
5. Infrastructure as code, so the design is repeatable and reviewable.
6. Recurring access reviews, including any emergency credentials.

The full rationale, limitations, and design decisions are in [`documentation/security-design.md`](documentation/security-design.md).

## 7. What I learned and what I would do differently

- **Passing tests did not mean the design was safe.** Every Security Engineer test behaved as designed, but the role's `cloudtrail:*` permission could still turn off the audit trail. I narrowed it, added an explicit deny, and re-tested.
- **Test the failures, not just the successes.** A policy that exists is not evidence. A denied request with a readable error message is.
- **Layered controls matter.** Identity-based and resource-based policies each blocked different things, and the bucket policy held even against the administrator role.
- **Session handling caused more trouble than the policies.** Signing in as several users from one machine took care and a repeatable routine.
- **Known gap:** one IAM user from setup was kept as an emergency login and not hardened further. It is recorded as an open item.

In a real environment I would define everything as code, use separate accounts, protect the audit trail at the organization level, and minimize standing credentials outside Identity Center. More detail, including the problems I hit and how I fixed them, is in [`documentation/lessons-learned.md`](documentation/lessons-learned.md).

---

## SOC 2 alignment

| Criterion | Supported by |
|---|---|
| CC6.1 Logical access security | Identity Center, MFA, KMS encryption |
| CC6.2 User authorization | Group-based provisioning, documented access review |
| CC6.3 Role-based access and least privilege | Four permission sets, segregation of duties |
| CC6.6 Boundary protection | Block Public Access |
| CC6.7 Data in transit | TLS-only bucket policy |
| CC7.2 Monitoring | CloudTrail management and data events |

See [`documentation/soc2-control-mapping.md`](documentation/soc2-control-mapping.md) for the full mapping and the gaps this project does not cover.

## Repository structure

```
aws-iam-security-architecture/
├── README.md
├── architecture/
│   └── iam-architecture.png
├── policies/
│   ├── developer-policy.json
│   ├── auditor-policy.json
│   ├── security-engineer-policy.json
│   ├── security-engineer-policy-v1.json
│   └── s3-encryption-policy.json
├── evidence/                     screenshots with account IDs redacted
└── documentation/
    ├── security-design.md
    ├── soc2-control-mapping.md
    ├── lessons-learned.md
    ├── access-review.md
    ├── developer-test-results.md
    ├── auditor-test-results.md
    ├── security-engineer-test-results.md
    └── admin-test-results.md
```

## Notes

- All data is fictional sample data. The company is fictional.
- AWS account IDs and key IDs are replaced with placeholders in the policy files, and are redacted in screenshots.
- - The billable resources (KMS key, S3 buckets, and CloudTrail) were removed or scheduled for deletion after testing. The IAM Identity Center configuration was retained at no cost.
