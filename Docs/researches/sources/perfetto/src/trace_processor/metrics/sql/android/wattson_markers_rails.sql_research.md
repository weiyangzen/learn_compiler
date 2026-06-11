# Research: sources/perfetto/src/trace_processor/metrics/sql/android/wattson_markers_rails.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/wattson_markers_rails.sql`
- Purpose: runs Wattson rail estimation over a single marker-defined period from `_wattson_markers_window`.
- Important symbols: `_wattson_period_windows` with hard-coded `period_id = 1`; final `wattson_markers_rails_output`.
- Dependencies/integration: imports `wattson.estimates` and `wattson.utils`; assumes exactly one start/stop marker pair.
- Risks/study notes: the “exactly one pair” requirement is only in comments; no visible validation exists here.
