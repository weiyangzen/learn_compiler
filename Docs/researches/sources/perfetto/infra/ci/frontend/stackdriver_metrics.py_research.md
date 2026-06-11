# Research: sources/perfetto/infra/ci/frontend/stackdriver_metrics.py

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/ci/frontend/stackdriver_metrics.py`
Purpose: metric descriptor catalog for custom Stackdriver metrics.

- Defines four metrics: `ci_job_queue_len`, `ci_job_queue_time`, `ci_job_run_time`, `ci_cl_completion_time`.
- All metric types are namespaced under `custom.googleapis.com/<PROJECT>/...`.
- Queue/run/completion timings are `INT64` seconds; queue length is an `INT64` gauge.
- Integration role: consumed by `main.py` both for descriptor creation and for type lookup during time-series writes.
- Study note: only `job_type` is modeled as a label, and only on job timing metrics.
