# Research: sources/perfetto/src/trace_processor/metrics/sql/android/wattson_rail_relations.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/wattson_rail_relations.sql`
- Purpose: core Wattson subsystem rollup logic that turns per-window base component power into CPU/GPU/TPU subsystem protos and shared metadata.
- Important symbols: `_wattson_base_components_avg_mw_instance`, macro `_get_valid_cpu_mw`, eight `_estimate_policyN_proto` views, `_estimate_cpu_subsystem_sum`, `_estimate_gpu_subsystem_sum`, `_estimate_tpu_subsystem_sum`, `_wattson_rails_metric_metadata`.
- Dependencies/integration: imports `wattson.aggregation`, `wattson.estimates`, `wattson.utils`; parameterized by `{{window_table}}`; all rail wrapper metrics reuse this file.
- Risks/study notes: CPU handling is explicitly shaped around eight CPUs/policies (`cpu0`..`cpu7`); devices outside that layout need upstream normalization.
