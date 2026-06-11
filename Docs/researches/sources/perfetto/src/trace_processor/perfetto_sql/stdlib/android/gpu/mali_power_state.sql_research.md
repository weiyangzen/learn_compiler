# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/gpu/mali_power_state.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/gpu/mali_power_state.sql`
Purpose: exposes Mali GPU power state as intervals. Important symbols: `android_mali_gpu_power_state`. Deps: `counters.intervals`, generic `counter_track` filtered by `mali_gpu_power_state`. Integration role: GPU idle/power-state companion to frequency metrics. Risks/study notes: vendor-specific to Mali naming; no enum-to-string mapping is provided.
