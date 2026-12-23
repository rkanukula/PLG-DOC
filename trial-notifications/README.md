# PLG trial lifecycle notifications (PTCI-5188)

## What this is
When a prospect signs up for a free Infoblox Platform trial, they should hear from us at the right moments. A small daily job checks every trial account and sends the notice that is due that day:

| Notice | When it is sent |
|---|---|
| **Started** | within 24 hours of the trial being created |
| **Countdown** | 14, 7, 5, 3, 2 and 1 day before the trial ends |
| **Ended** | within 24 hours after the trial ends |

Notices go to the account's CSP users, in-app and by email, through the existing notifications platform. Each account is judged on its own dates, so trials created on different days get notices on their own schedules.

## Status (12/23)
The first slice (Started, Countdown, Ended for self-signup trials) is built and in review, tested in us-dev-5. Converted accounts, deletion-date notices and product/feature trials are not built yet. Details in [status-and-open-questions.md](status-and-open-questions.md).

## Where to start
| If you want to... | Read |
|---|---|
| Understand the design and why | [hld.md](hld.md) |
| Know exactly what the job does, or run it locally | [how-it-works.md](how-it-works.md) |
| Deploy it | [deploy.md](deploy.md) |
| See what is blocked and who owns each question | [status-and-open-questions.md](status-and-open-questions.md) |

## Links
- Code: https://github.com/Infoblox-CTO/plg-trial-notification-service (first slice: PR #1)
- Epic: https://infoblox.atlassian.net/browse/PTCI-5188 (fix version 27.2)
- Earlier version in identity (superseded): Infoblox-CTO/athena-identity-service#5896

## Good to know
- The job keeps no state and deletes nothing. It only reads accounts and licences, then publishes notices.
- The notifications platform does not drop duplicates. Do not run the job by hand on the same day as the scheduled run, outside testing.
- The deletion date in the Ended notice is trial end + 120 days. It is calculated, not read from the tenant's real deletion schedule.
