# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/battery/doze.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/battery/doze.sql`
Purpose: exposes light and deep Doze state machines as interval tables. Important symbols: `android_light_idle_state`, `android_deep_idle_state`, both built from `counter_leading_intervals!` over `DozeLightState`/`DozeDeepState`. Deps: `counters.intervals`; integration role is state-name normalization for power-idle analysis. Risks/study notes: enum mappings are explicit but partial (`unmapped` fallback), and no gap-filling means absent counters produce no coverage.
