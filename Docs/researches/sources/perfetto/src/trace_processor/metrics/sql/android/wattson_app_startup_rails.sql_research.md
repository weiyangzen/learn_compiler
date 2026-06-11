# Research: sources/perfetto/src/trace_processor/metrics/sql/android/wattson_app_startup_rails.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/wattson_app_startup_rails.sql`
- Purpose: computes Wattson subsystem energy estimates scoped to each Android app startup window.
- Important symbols: `_app_startup_window`; `RUN_METRIC('android/wattson_rail_relations.sql', 'window_table', '_app_startup_window')`; final `wattson_app_startup_rails_output`.
- Dependencies/integration: imports `android.startup.startups`; wraps generic Wattson rail relations with startup-specific periods.
- Risks/study notes: accuracy inherits all assumptions from the Wattson power model; period naming is absent here, only `period_id`.
