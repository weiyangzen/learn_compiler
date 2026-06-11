# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/entity_state_residency.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/entity_state_residency.sql`
Purpose: converts entity-state residency counters into interval samples with ratio-of-time metrics. Important symbols: `android_entity_state_residency`, parsing CTE `filtered_track_info`, ratio computation from successive cumulative values. Deps: `counter`, `counter_track` of `type = 'entity_state'`. Integration role: normalized power-state residency reporting for Android power config traces. Risks/study notes: track-name parsing assumes `Entity residency: <entity> is <state>` and `state_time_ratio` divides by `dur`, so missing next sample leaves NULL-like behavior upstream.
