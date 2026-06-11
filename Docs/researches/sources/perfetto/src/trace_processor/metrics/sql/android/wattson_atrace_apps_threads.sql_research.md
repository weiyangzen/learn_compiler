# Research: sources/perfetto/src/trace_processor/metrics/sql/android/wattson_atrace_apps_threads.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/wattson_atrace_apps_threads.sql`
- Purpose: per-CUJ task/thread energy attribution companion to the CUJ rail metric.
- Important symbols: `_atrace_apps_window`; `RUN_METRIC('android/wattson_tasks_attribution.sql', ...)`; joins `_wattson_per_task` with `android_jank_cuj` for `period_name`.
- Dependencies/integration: imports CUJ/startup/Wattson modules, though startup import is not directly referenced in visible SQL.
- Risks/study notes: visible file includes `android.startup.startups` without local use, suggesting shared dependency expectations rather than direct necessity.
