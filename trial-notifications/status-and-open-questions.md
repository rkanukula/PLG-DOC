# Status and open questions (12/23)

**Status:** the first slice (Started, Countdown, Ended for self-signup trials) is code-complete and in review (PR #1, CI green). Deployed in dry run and tested in us-dev-5: a dry run over 61 accounts had no failures, and a real send to a test account delivered all 8 notices in-app. Email delivery is not verified.

## Blocked
| Question | Owner | Blocks |
|---|---|---|
| Converted accounts: is "holds a paid licence that has not ended" the right conversion signal, and which team owns it? | Mark Blanford | the next slice, deactivate/reactivate |
| Deletion date (PTCI-6062): where is the real date stored, and what is the reference for Day 30/113/120? | Mark Blanford, Deepak D S | Day 30/113/120 notices, an accurate date in the Ended notice |
| Existing-customer trials (PTCI-6710): source of truth and event owner | unanswered | moved to 27.3 |

## Needs confirmation
- Started timing: is the identity account's `created_at` the provisioning time? (PTCI-6193 owners)
- AC #13 classification: subtype `license` or category `license`? (notifications team)
- Group preferences: does the platform apply the account's notification groups to our events? (notifications team)
- Deployment path: Jenkins job, domain and team, namespace (DevOps)

## Not in the first slice
Day 30/113/120 and Converted notices, product/feature trial notices, Deactivated/Reactivated (in scope for 27.2), the Deactivate link, trial extension. Follow-up tickets are needed so PTCI-5188 is not closed against the first PR.
