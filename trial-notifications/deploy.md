# Deploy

## Manual install (dev-5 test, what was done)
```bash
helm upgrade --install plg-trial-notifier helm/plg-trial-notification-service -n identity \
  --set cronjob.enabled=true --set dryRun=true \
  --set cspUrl=https://csp.us-dev-5.eng.test.infoblox.com \
  --set image.repository=<registry>/plg-trial-notification-service --set image.tag=<tag> \
  --set interservice.secretName=identity-svc-svc-secret \
  --set notice.contactSalesUrl=https://www.infoblox.com/contact/ \
  --set notifications.host=pubsub.pubsub.svc --set notifications.topic=events-env-5
```
The chart ships disabled and in dry run. Start with `dryRun=true`, check the logs, then set `dryRun=false`.

## Real route: deployment-configurations (DC) repo
Services are deployed from `Infoblox-CTO/deployment-configurations`:
1. Add `configspec/apps/platform-domain/plg-trial-notification-service/app.yaml` (namespace `identity`).
2. Set the version to `dnd` in `envs/plg-trial-notification-service-version.txt`.
3. Base values in `envs/plg-trial-notification-service-values.yaml`; per-cluster values in `envs/dev/<cluster>/...-values.yaml`.
4. Merge PR #1 so CI (`finalize`) publishes the chart, then write the chart version into `envs/dev/<cluster>/plg-trial-notification-service-version.txt`.
5. Open the DC PR. CODEOWNERS approve, `ib-pr-bot` merges, the pipeline deploys.

Open points for DevOps: the Jenkins job path, domain and team, sharing the `identity` namespace, and the CRD dependency (`notifications-config-crds`).

## CI
Private Go modules need the org secret `GITPAT`. `lint` and `test` set `GOPRIVATE` and a step-scoped `insteadOf` rule. The `build` job runs `go mod vendor`, and the Dockerfile builds with `-mod=vendor`, so the image build needs no credentials. `finalize` runs only on a push to `main`.
