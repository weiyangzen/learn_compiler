# Research: sources/perfetto/protos/perfetto/metrics/android/wattson_in_time_period.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/wattson_in_time_period.proto`
Purpose: models Wattson power estimates for named periods and subsystems. Key symbols: `AndroidWattsonTimePeriodMetric` with `metric_version`, `power_model_version`, `is_crude_estimate`; repeated `AndroidWattsonEstimateInfo`; nested CPU/GPU/TPU subsystem estimates with fixed policy/cpu slots and `estimated_mw`/`estimated_mws`. Dependencies/integration: imported into `metrics.proto` for multiple root fields such as startup/trace/marker rail estimates. Risks/study notes: fixed `policy0..policy7` and `cpu0..cpu7` slots assume bounded topology; estimates are version-sensitive by design and should not be compared across model versions.
