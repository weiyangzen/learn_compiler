# Research: sources/perfetto/infra/ci/frontend/cron.yaml

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/ci/frontend/cron.yaml`
Purpose: App Engine cron configuration.

- Single job calls `/gh/update_metrics` every 2 minutes.
- Integration role: periodic metrics computation/Stackdriver publishing loop for CI queue and runtime metrics.
- Risk/study note: queue length autoscaling depends on this endpoint staying healthy.
