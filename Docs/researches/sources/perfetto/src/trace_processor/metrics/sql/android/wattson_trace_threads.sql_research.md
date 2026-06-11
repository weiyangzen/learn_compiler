# Research: sources/perfetto/src/trace_processor/metrics/sql/android/wattson_trace_threads.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/wattson_trace_threads.sql`
- Purpose: whole-trace thread/task attribution counterpart to `wattson_trace_rails.sql`.
- Important symbols: `_wattson_period_window`; `RUN_METRIC('android/wattson_tasks_attribution.sql', ...)`; final `wattson_trace_threads_output`.
- Dependencies/integration: imports `wattson.estimates` and `wattson.tasks.task_slices`; exposes repeated task protos for one whole-trace period.
- Risks/study notes: same flattening tradeoff as whole-trace rails; task-level signal may be dominated by long-lived background work.
