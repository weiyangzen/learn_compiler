# Research: sources/perfetto/protos/perfetto/metrics/android/mem_unagg_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/mem_unagg_metric.proto`
Unaggregated per-process memory time series, with repeated values for anon/file RSS, swap, and combined anon+swap. No imports. It is the detailed counterpart to `mem_metric.proto`; main risk is interpreting per-sample `oom_score` and `value` without explicit sampling-source metadata in the schema.
