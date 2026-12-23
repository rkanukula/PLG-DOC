# HLD: PLG trial lifecycle notifications (PTCI-5188)

Updated Dec 23, 2026. Epic: https://infoblox.atlassian.net/browse/PTCI-5188 (fix version 27.2)

## 1. Overview
The epic sends customer-facing notices across the lifecycle of every PLG trial, in-app and by email, through the existing notifications platform. It covers two trial types: full-platform trials for new prospects who sign up on infoblox.com (BLOXTRIAL accounts), and product/feature trials for existing customers. Trials run 30 days. Every notice is `type: account, subtype: license` (AC #13).

**Status.** The first slice of the full-platform track (Started, Countdown, Ended) is built, in review (PR #1) and tested in us-dev-5. The code lives in the new repo `plg-trial-notification-service`; it moved from athena-identity-service (PR #5896, superseded). The product/feature track is on hold and existing-customer trials move to 27.3 (PTCI-6710).

### Goals
- Send each notice once, at its trigger, to the right recipients.
- Raise urgency as the end approaches (14, 7, 5, 3, 2, 1 days).
- Use different wording for full-platform, Platform Credits and legacy-licensing trials. A legacy customer is never told their service auto-converts.
- Hold no trial state of its own: read it from the system of record.

### Non-goals
- Provisioning, activation, conversion and deletion of trials (PTCI-6193, PTUI-4619, PTCI-6036, PTCI-6062).
- A recipient-selection UI. The account administrator picks individual users or notification groups through the account's existing notification preferences.
- Auto-dismissal of earlier countdown notices. No such behaviour exists today; it would be new scope.
- Trial extension notices (PTCI-6061, future phase).

## 2. Requirements
| Notice | Full-platform | Product/feature | Trigger | First slice |
|---|---|---|---|---|
| Started | Yes | Yes | tenant provisioned | Yes: first 24 h after account creation |
| Countdown 14/7/5/3/2/1 | Yes | Yes | days before trial end | Yes |
| Ended | Yes | Yes | trial end | Yes: first 24 h after end |
| Converted | Yes | Yes | purchase confirmed | No: converted accounts are skipped |
| Portal access ending | Day 30 | No | Day 30 after expiry | No |
| Deletion in 7 days | Day 113 | No | Day 113 | No |
| Tenant deleted | Day 120 | No | Day 120 | No |
| Deactivated / reactivated | No | Platform Credits only | admin action | No (in scope for 27.2) |
| Trial extended | Future | No | extension | No |

**Content.** Every notice names what is in trial, the end date in UTC and what happens at the end. Full-platform reminders say services turn off with no grace period, warn that devices still sending DNS to Infoblox stop resolving names, and include Contact Sales. Platform Credits trials convert automatically and offer a Deactivate link to the Product Catalog page; legacy-licensing trials turn off at the end and point to Contact Sales.

**Recipients.** CSP users, chosen by the account administrator through the account's notification groups and preferences. Notices after expiry on full-platform trials go by email.

## 3. Architecture
A daily CronJob reads accounts and licences, decides which notice each account is due, and publishes one event per notice to the notifications platform, which resolves recipients and delivers.

```
 identity API        licensing service
 GET /v2/saas_accounts   GET /licensing/v1/account/licenses
        \                  /
      plg-trial-notification-service (CronJob, daily)
        list accounts -> read licences -> decide notice due -> build + publish
                              |
                    notifications platform (one ACCOUNT event per notice)
                              |
              recipients (account notification groups) -> in-app + email
```

- Accounts: sfdc id matches `BLOXTRIAL` + 9 digits, state active or disabled.
- Licences are read per account through a bounded worker pool (`--concurrency`, default 8), so a slow licensing service cannot push the run past its timeout.
- The pipeline owns recipients, templates and channels; the job sets none of them.

## 4. Key design decisions
| Decision | Choice | Rationale and trade-off |
|---|---|---|
| Trigger | Daily Kubernetes CronJob that polls | No trial lifecycle event exists on the bus (PTCI-6710). Polling needs no change from the data owner. Cost: a missed day is not caught up. |
| Trial end | Latest evaluation licence `end_date`, read each run; fallback creation + 30 days | The licence is the real end and follows extensions. A failed read fails the account and is never treated as "no licence". |
| Started and Ended windows | First 24 h after creation and after the end | A daily run finds each once. A run later than 24 h after the window opens loses the notice. |
| Countdown | UTC calendar days to the end date: 14, 7, 5, 3, 2, 1 | Independent of the run's time of day. |
| De-duplication | No job-side state. The event location is `trial-<csp_id>-<milestone>-<end yyyymmdd>`, with a fingerprint over account, milestone and end time | The platform does not drop duplicate fingerprints (observed: the same notice published twice appears twice). One send per notice therefore depends on the daily window and the CronJob settings. |
| Converted accounts | A non-evaluation licence that has not ended means converted: no trial notices | Avoids telling a paying customer their trial ends. The signal and its owner are unconfirmed. |
| Deletion date | Trial end + 120 days | The tenant's real deletion schedule (PTCI-6062) is not readable yet; a delayed deletion would show a wrong date. |
| Recipients | Left to the platform | The dispatcher resolves them from the account's notification groups. |
| Rollout safety | Chart ships disabled and in dry run | Test flags (`--now`, `--only.accounts`) refuse a real send that could notify every tenant. |

## 5. Deployment, security and operations
- **Deployment.** One Helm chart renders a CronJob (`concurrencyPolicy: Forbid`, `backoffLimit: 0`, `restartPolicy: Never`), a service account and optional `EventSubtype` objects (type ACCOUNT, category license; need the EventSubtype CRD). Deployed from the deployment-configurations repo into the `identity` namespace; see deploy.md.
- **Configuration.** Trial length 30, retention 120, countdown days, concurrency and URLs come from chart values.
- **Security.** The job authenticates to the identity and licensing APIs with the inter-service token from a Kubernetes secret (environment variable, not a flag). It reads accounts and licences and deletes nothing. Notice bodies are HTML-escaped, and account names have braces stripped before reaching the platform's templates.
- **Observability.** Each run logs counts: listed, unusable, skipped on purpose, converted, not due, sent, would send, failed. Reads and publishes retry on network errors, 429 and 5xx. Any failed account makes the job exit non-zero. Open item: an alert on a failed or missing daily Job.
- **Testing.** Unit tests (about 98% coverage of the notice logic, with the race detector) plus CI. A dry run in us-dev-5 over 61 accounts had no failures. A real send of all 8 notices to a test account was delivered in-app; email delivery is not verified.
- **CI.** Private modules use the org secret `GITPAT` (lint and test); the build job vendors modules so the image build needs no credentials.

## 6. Risks, open questions and phasing
| Risk or question | Impact | Owner or next step |
|---|---|---|
| Conversion signal and its owner unconfirmed | Wrong accounts get, or miss, trial notices; also blocks deactivate/reactivate | Mark Blanford |
| Deletion date computed, not read (PTCI-6062) | Ended notice may show a wrong date; blocks Day 30/113/120 | Mark Blanford, Deepak D S |
| `created_at` may not equal provisioning time | Started goes out at the wrong time | PTCI-6193 owners |
| AC #13: subtype or category `license` | Wrong classification | Notifications team |
| Platform does not deduplicate | A re-run or retry duplicates notices | Keep `Forbid` and `backoffLimit: 0`; ask the platform about an idempotency key |
| Daily 24 h windows, no sent record | A late run loses a notice | Consider calendar-day windows or a sent record |
| No trial lifecycle event; trial design being revised | Blocks the product/feature track | PTCI-6710, PTCI-6968 |
| Events client pinned to a 2019 version | Some fields cannot be set | Upgrade as a separate change |
| Missed-run alerting not defined | A silent failure loses a day's notices | Alert on a failed or absent daily Job |

**Phasing**
1. **Slice 1 (built):** full-platform Started, Countdown and Ended. Dry run first, then real sends for a small allow-list.
2. **Slice 2:** Converted, and Day 30/113/120 once the deletion date source is known.
3. **Slice 3:** product/feature notices (Platform Credits and legacy), plus deactivate and reactivate confirmations, once trial state and the event owner are decided.
4. **Future:** trial extended (PTCI-6061).
