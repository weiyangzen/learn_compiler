# Research: sources/perfetto/src/trace_processor/metrics/sql/android/wattson_markers_threads.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/wattson_markers_threads.sql`
- Purpose: attributes thread/task energy inside the single marker-defined Wattson period.
- Important symbols: `_wattson_period_window`; `RUN_METRIC('android/wattson_tasks_attribution.sql', ...)`; output proto hard-codes `metric_version = 4`, `power_model_version = 1`.
- Dependencies/integration: imports `wattson.estimates`, `wattson.tasks.task_slices`, `wattson.utils`.
- Risks/study notes: unlike other Wattson wrappers, version fields are hard-coded directly rather than read from shared metadata.
