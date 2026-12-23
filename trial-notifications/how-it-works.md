# How it works

## What the job does
A Kubernetes CronJob runs once a day (`30 4 * * *` by default). Each run:
1. Lists self-signup trial accounts from the identity API: `GET /v2/saas_accounts`, filter `sfdc_account_id~"^BLOXTRIAL[0-9]{9}$"`, state active or disabled.
2. Reads each account's licences: `GET /licensing/v1/account/licenses?account_id=<csp_id>`. Accounts are handled by a bounded worker pool (`--concurrency`, default 8).
3. Works out which notice, if any, is due for that account today.
4. Publishes one `ACCOUNT` event per due notice through `atlas.notifications.events.client`. The platform resolves recipients and delivers.

The job keeps no state and deletes nothing. Each account is judged on its own dates, so trials created on different days (12 Dec, 15 Dec, 20 Dec...) get notices on their own schedules.

## Notices
| Notice | Due |
|---|---|
| Started | first 24 h after the account is created |
| Countdown | 14, 7, 5, 3, 2, 1 UTC calendar days before the trial end |
| Ended | first 24 h after the trial end |

- **Trial end** is the `end_date` of the latest evaluation licence. If none exists, creation time + 30 days.
- **Converted** accounts (a non-evaluation licence that has not ended) get no trial notices.
- **Deletion date** in the Ended notice is trial end + 120 days. It is computed, not read from the tenant's deletion schedule.
- A disabled account only gets the notices after the end.

## Notification classification
Events are type `ACCOUNT` with subtypes `platform_trial_started`, `platform_trial_countdown`, `platform_trial_ended`, registered as `EventSubtype` objects with category `license`. The epic (AC #13) says `type: account, subtype: license`; whether that means the subtype or the category is being confirmed with the notifications team.

## Duplicates
The platform does **not** drop duplicate fingerprints: publishing the same notice twice shows two notifications. One send per notice relies on the daily window and on the CronJob settings (`concurrencyPolicy: Forbid`, `backoffLimit: 0`). Do not trigger a manual run on the same day as the scheduled run outside testing.

## Retries and failures
Account list, licence reads and publishes retry on network errors, 429 and 5xx. Any failed account makes the job exit non-zero, so the failed Job is visible.

## Test locally
```bash
export GOPRIVATE='github.com/Infoblox-CTO/*'
make all                                   # fmt, vet, race tests, build
python3 scripts/mock-csp.py &              # mock identity + licensing on :8099, token "local"
INTERSERVICE_TOKEN=local go run ./cmd/trial-notifier --csp.url=http://localhost:8099 --dry.run=true
```
Useful flags: `--only.accounts=<csp id>`, `--now=<time>` (a real send with `--now` needs `--only.accounts`), `--dry.run`.
