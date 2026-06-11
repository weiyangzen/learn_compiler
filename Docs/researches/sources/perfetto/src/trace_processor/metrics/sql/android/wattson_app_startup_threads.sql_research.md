# Research: sources/perfetto/src/trace_processor/metrics/sql/android/wattson_app_startup_threads.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/wattson_app_startup_threads.sql`
- Purpose: attributes Wattson-estimated energy to individual tasks/threads within each app startup period.
- Important symbols: `_app_startup_window`; `RUN_METRIC('android/wattson_tasks_attribution.sql', 'window_table', '_app_startup_window')`; final `AndroidWattsonTasksAttributionMetric`.
- Dependencies/integration: imports `android.startup.startups`, `wattson.estimates`, `wattson.tasks.task_slices`; period scoping matches startup windows.
- Risks/study notes: task attribution quality depends on `wattson_threads_aggregation!` and task-slice coverage; metadata is delegated to the shared Wattson tasks module.
