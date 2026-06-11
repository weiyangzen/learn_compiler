# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/battery_stats.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/battery_stats.sql`
Purpose: decodes `battery_stats.*` counters/events into human-readable state intervals and synthetic slices. Important symbols: function `android_battery_stats_counter_to_string`, views `android_battery_stats_state` and `android_battery_stats_event_slices`. Deps: base counter/slice/track tables plus helper macros like `cast_int!`, `cast_string!`; integration role is a high-level adapter for BatteryStats trace semantics. Risks/study notes: extensive hard-coded enum/name logic is brittle to upstream naming changes, and event slice construction assumes `+`/`-` prefixes plus matching suffix keys.
