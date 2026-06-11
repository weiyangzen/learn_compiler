# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/tracks.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/tracks.sql`
- Purpose: canonical track surface plus typed `thread_track`, `process_track`, `cpu_track`, and deprecated `gpu_track`. Integration: turns generic `__intrinsic_track` rows into join-friendly categories used throughout the stdlib. Risks/study notes: typed tables infer association through `args` keys and `event_type = 'slice'`; `gpu_track` is explicitly inconsistent/deprecated and should not be treated as a stable abstraction.
