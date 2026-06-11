# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/counters.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/counters.sql`
- Purpose: typed counter-track taxonomy plus legacy alias `counters`. Important symbols: `counter_track`, `cpu_counter_track`, `gpu_counter_track`, `process_counter_track`, `thread_counter_track`, `perf_counter_track`; most derive dimensions from `args`/`extract_arg`. Integration: normalizes generic `__intrinsic_track` counter rows into join-friendly typed tables. Risks/study notes: track typing depends on dimension keys like `cpu`/`upid`/`utid`; `counters` preserves legacy `name`/`unit`, so consumers may accidentally rely on deprecated columns.
