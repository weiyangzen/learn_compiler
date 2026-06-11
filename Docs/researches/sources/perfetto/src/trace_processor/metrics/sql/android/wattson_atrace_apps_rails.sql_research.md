# Research: sources/perfetto/src/trace_processor/metrics/sql/android/wattson_atrace_apps_rails.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/wattson_atrace_apps_rails.sql`
- Purpose: computes Wattson subsystem estimates per Android CUJ/jank window.
- Important symbols: `_wattson_cuj_windows` from `android_jank_cuj`; joins `_estimate_subsystems_sum` back to CUJ names in output.
- Dependencies/integration: imports `android.cujs.base` and `wattson.estimates`; reuses the generic rail-relations metric with CUJ periods.
- Risks/study notes: correctness depends on `android_jank_cuj` quality; CUJ IDs become the Wattson `period_id`.
