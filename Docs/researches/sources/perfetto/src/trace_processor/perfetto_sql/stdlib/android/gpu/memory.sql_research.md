# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/gpu/memory.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/gpu/memory.sql`
Purpose: selects per-process GPU memory counters from a general Linux memory helper surface. Important symbols: `android_gpu_memory_per_process`. Deps: `linux.memory.general`, `_all_counters_per_process`. Integration role: thin Android alias over generic per-process counter extraction. Risks/study notes: availability depends on upstream general-memory module surfacing a `GPU Memory` counter name exactly.
