# Research: sources/perfetto/src/trace_processor/metrics/sql/android/wattson_tasks_attribution.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/wattson_tasks_attribution.sql`
- Purpose: generic task/thread attribution layer for Wattson energy within an arbitrary window table.
- Important symbols: `_wattson_thread_attribution` via `wattson_threads_aggregation!`, `_wattson_per_task` packing repeated `AndroidWattsonTaskInfo`, `_wattson_tasks_metric_metadata`.
- Dependencies/integration: imports Wattson aggregation/estimates/utils; parameterized by `{{window_table}}`; consumed by the `*_threads.sql` wrappers.
- Risks/study notes: attribution groups by `(thread identity, period)` and discards CPU dimension; that is intentional for task-centric output but loses per-core detail.
