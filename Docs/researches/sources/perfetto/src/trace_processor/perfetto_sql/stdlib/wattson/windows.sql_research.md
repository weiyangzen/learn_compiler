# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/windows.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/windows.sql`
Purpose: defines standardized analysis windows for marker-based, full-trace, app-startup, and CUJ-based Wattson reporting. Important symbols: `wattson_window_markers`, `wattson_window_trace`, `wattson_window_app_startup`, and `wattson_window_atrace_apps` all normalize to `(ts, dur, period_id)`. Dependencies/integration: uses Android CUJ/startup modules and `_wattson_markers_window`, and is intended as the input contract for windowed aggregation macros. Risks/study notes: marker windows only exist if markers are present; all views hardcode a single `period_id = 1` except startup/CUJ modes.
