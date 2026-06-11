# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/screen_state.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/screen_state.sql`
Purpose: converts the `ScreenState` counter into filled intervals with simplified and full state labels. Key symbols: `android_screen_state`; dependencies are `counters.intervals` and `intervals.fill_gaps`. Integration role: standard device-screen-state dimension used by job and power analyses. Risks/study: enum mapping is hardcoded to Display.java values; unknown counter values become `'unknown'`.
