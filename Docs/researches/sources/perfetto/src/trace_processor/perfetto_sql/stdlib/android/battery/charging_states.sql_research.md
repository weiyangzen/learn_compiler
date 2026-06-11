# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/battery/charging_states.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/battery/charging_states.sql`
Purpose: converts `BatteryStatus` counter samples into gap-filled charging-state intervals. Important symbols: `android_charging_states`, helper CTEs `_counter` and `_intervals`, use of `counter_leading_intervals!` and `_intervals_fill_gaps!`. Deps: `counters.intervals`, `intervals.fill_gaps`; integration role is canonical intervalization of coarse charging state telemetry. Risks/study notes: unknown/invalid enums are mapped via gap-fill defaults, `track_id` is forced to `0` in the synthetic counter input, and semantic accuracy depends on the fill-gaps macro behavior not shown here.
