# Research: sources/perfetto/infra/ci/frontend/main.py

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/ci/frontend/main.py`
Purpose: Flask App Engine backend serving CI/GitHub data and exporting Stackdriver metrics.

- Sets required OAuth scopes at import time and initializes global `ndb.Client`.
- GitHub endpoints:
  - `/gh/pulls`, `/gh/checks/<sha>`, `/gh/patchsets/<pr>`, `/gh/commits/main`, `/gh/runners`, `/gh/workflows`
  - all proxy or aggregate GitHub REST data using an installation token cached for 1 hour.
- Metrics endpoints/logic:
  - `/_ah/start` calls `create_stackdriver_metric_definitions`.
  - `/gh/update_metrics` computes queue length and successful-workflow timing metrics, writes them via `write_metrics`, and deduplicates with Datastore `MetricFlag`.
- Job-name normalization uses `JOB_TYPE_RE`; SHA validation uses `HEX_RE`.
- Integration role: operational API behind the CI dashboard and autoscaler signal generation.
- Risks/study notes: `gh_req(headers={}, params={})` uses mutable default dicts; many GitHub calls lack explicit error handling/rate-limit logic; `datetime.fromisoformat` is used on GitHub timestamps and assumes acceptable formatting; duplicate metric suppression is per-workflow ID only.
