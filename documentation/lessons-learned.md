# Lessons Learned

## What I set out to prove

That I could design and validate an access-control architecture where each role gets only the access it needs, privileged access is protected with MFA, sensitive data is encrypted, and every claim is backed by a test that tries to break it.

## What worked well

- **Testing the failures, not just the successes.** Running 26 distinct allow/deny tests (32 runs, counting the re-test after hardening) turned a configuration exercise into control validation. A policy that exists is not evidence. A denied request with a readable error message is.
- **Layered controls.** Identity-based policies (permission sets) and resource-based policies (the bucket policy) each blocked different things, and the combination held up even against the administrator role.
- **Reading the error text.** Every denial named its cause: a resource-based policy, an explicit deny in an identity-based policy, or the absence of any allow. That made troubleshooting and explaining results much faster.

## Problems I hit and how I solved them

| Problem | Cause | Fix and takeaway |
|---|---|---|
| The Region dropdown showed "Global" and would not change | Billing and Budgets are global services | Set the Region when opening a Region-based service, and confirm it before enabling Identity Center |
| The Identity Center setup screen offered different options than the documentation I was following | The console had changed since the instructions were written | I checked current AWS documentation and chose a single-Region instance. Console screens drift, so verify against current docs |
| The inline policy editor reported errors on pasted JSON | The editor already contained default text, and pasting added to it | Clear the editor first, then paste |
| `Policy has invalid resource` when saving the bucket policy | The bucket name was misspelled, and one resource line was duplicated where a bucket-level ARN belonged | Bucket names cannot be renamed, so I deleted and recreated the bucket with the correct spelling and fixed the policy. Copy resource names from the console instead of retyping them |
| Invitation emails for three users expired | Invitations are valid for 7 days | Resent a password-reset email from each user's page. Activate users promptly |
| Signing in as one user dropped me into another user's session | Incognito windows share a session, and the browser and the CLI both keep saved Identity Center logins | Use one fresh incognito window per user, run `aws sso logout` between personas, and verify identity with `aws sts get-caller-identity` before testing |
| A CLI profile for the Auditor was created with the Developer role | The CLI reused the previous user's saved login without asking me to sign in | Cancelled, logged out, removed the broken profile block from the CLI config file, and recreated it. Always verify the role name during setup |
| A typed command ended up as the CLI output setting | I answered a configuration prompt with a command instead of a value | Edited the config file. Answer each prompt with only its value |
| The developer's console showed "access denied" in the account menu | The role was never granted permission to read account information | This was least privilege working. The console experience reflects the policy |
| A read of a restricted file returned only `403 Forbidden` | `aws s3 cp` checks the object with a HEAD request, and HEAD responses carry no message | Re-ran the read with `aws s3api get-object` to get the full AccessDenied explanation |
| Commands failed with "expected one argument" or "path does not exist" | PowerShell variables disappear when the window closes, and I had started in the wrong folder | Re-set the variables each session and confirmed the working folder before testing |
| The first CloudTrail option offered no log file validation | The simplified quick-create form hides advanced settings | Used the full Create trail workflow |

## What the hardening round taught me

After the first round of testing, I reviewed the design as a skeptic and made a second pass.

- **Passing tests did not mean the design was safe.** Every Security Engineer test behaved as designed, yet the role's `cloudtrail:*` permission could still switch off the audit trail. I narrowed the policy to specific actions, added an explicit deny on trail changes and data access, and re-ran the tests, including an attempt to stop logging that I had deliberately not run before.
- **Test a risky control only after the safeguard exists.** I held back the `stop-logging` test until the deny was in place, with a documented step to restart logging if it unexpectedly succeeded.
- **Data events are not in Event history.** Management events appear in the console's Event history, but object-level events are delivered to the log bucket in S3 and can take several minutes to arrive.
- **Scope logging deliberately.** A predefined "log all events" option would have logged every bucket, including the log bucket. A custom selector limited to the sensitive bucket gave the evidence I needed at minimal cost.
- **An access review is mostly a documentation exercise.** Listing who holds which role and writing down a decision for each assignment fills a gap that tooling alone does not.
- **I chose to keep the setup IAM user as an emergency login.** I did not harden it further in this exercise, so I recorded it as an accepted exception and an open item instead of claiming a clean result. Standing credentials outside Identity Center bypass its session limits, which is the tradeoff I accepted.

## What surprised me

- A bucket policy denies requests even when default encryption is on, because policy conditions evaluate the request before default encryption applies.
- The most privileged role still could not upload unencrypted data, which shows how resource-level controls complement identity controls.
- Restricted roles affect even the console experience, not just the CLI.
- Authentication and session handling caused more trouble than the policies did.

## What I would do differently in a real environment

1. Define everything as infrastructure as code so the environment is repeatable and reviewable, and so policy values are not copy-pasted by hand.
2. Use separate accounts for production and workloads, with service control policies that protect logging and encryption keys.
3. Replace standing administrator access with just-in-time, approved, time-limited access.
4. Start the Security Engineer role with specific actions from the beginning instead of service-level wildcards, and prevent that role from stopping the audit trail (the hardening round fixed this after the first tests).
5. Connect Identity Center to the company identity provider and automate joiner, mover, and leaver changes.
6. Encrypt and protect CloudTrail logs and alert on denied and privileged actions. Data events for the sensitive bucket were enabled in the hardening round.
7. Schedule periodic access reviews of group membership.
8. Use a password manager and a documented naming convention from the start, and record test results as I go.
9. Minimize standing credentials outside Identity Center. Any emergency IAM user should require MFA, hold no access keys, be stored in a vault, and trigger an alert on every sign-in.

## How this maps to a real job

The work practiced the same loop used in access governance: understand the business need, define roles, implement least privilege, test that the controls hold, document evidence, and recommend improvements.
