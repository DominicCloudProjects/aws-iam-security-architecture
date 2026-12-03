# Access Review: SecureCloud Financial Services

**Review date:** 2026-11-30
**Reviewer:** [Your name]
**Scope:** All IAM Identity Center users, groups, and permission set assignments for the SecureCloud AWS account
**Review type:** Periodic user access review (lab exercise)

## Purpose

Confirm that every person with access to the AWS account still needs it, that each person holds only the role their job requires, and that privileged access is limited to people who need it. Periodic access reviews support SOC 2 criteria CC6.2 and CC6.3.

## Method

1. Listed the members of each IAM Identity Center group.
2. Listed the permission set assigned to each group for the account.
3. Compared each assignment with the person's job function.
4. Recorded a decision and any follow-up action.

## Users and group membership

| User | Job function | Group | Permission set | Session | Privileged? |
|---|---|---|---|---|---|
| `alex.admin` | Cloud Administrator | `CloudAdministrators` | `SecureCloudAdministrator` | 1 hour | Yes |
| `sam.security` | Security Engineer | `SecurityEngineers` | `SecureCloudSecurityEngineer` | 1 hour | Limited |
| `dana.dev` | Developer | `Developers` | `SecureCloudDeveloper` | 4 hours | No |
| `audrey.audit` | Auditor | `Auditors` | `SecureCloudAuditor` | 4 hours | No |

## Review findings

| Check | Finding | Decision |
|---|---|---|
| Each user belongs to exactly one group | Confirmed | Retain |
| Access is assigned to groups, not directly to users | Confirmed | Retain |
| Only one person holds administrator access | Confirmed (`alex.admin`) | Retain |
| MFA is registered for every user | Confirmed | Retain |
| No user holds a role beyond their job function | Confirmed | Retain |
| Security Engineer permissions are narrower than at initial design | Narrowed during hardening v2 (see below) | Retain |
| No standing IAM users or access keys remain from setup | [Fill in after cleanup] | [Fill in] |

## Changes made as a result of the review

1. Security Engineer policy narrowed from service-level wildcards to specific read actions, with explicit denies on stopping or modifying the audit trail and on reading data.
2. [Fill in the result of the root user and setup IAM user cleanup.]

## Evidence

- Group membership: `evidence/access-review-groups.png`
- Permission set assignments: `evidence/group-assignments.png`

## Next review

In a real environment this review would repeat on a fixed schedule (for example quarterly for privileged roles) and whenever someone joins, changes roles, or leaves. Removal of access when a person leaves would be tied to the HR process.

## Limitations

- Review performed by the same person who built the environment, which would not satisfy independence expectations in a real audit.
- Four users only; no automation or access-review tooling.
