# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/summary/threads.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/summary/threads.sql`
- Purpose: thread-level availability summary. Symbols: `_sched_summary`, `_thread_track_summary`, `_perf_sample_summary`, `_instruments_sample_summary`, `_thread_available_info_summary`. Integration: per-thread inventory for UI summary panes and process rollups. Risks: idle threads are excluded from sched summary but can still appear from other data sources; absence is represented by zero-filled coalesces.
