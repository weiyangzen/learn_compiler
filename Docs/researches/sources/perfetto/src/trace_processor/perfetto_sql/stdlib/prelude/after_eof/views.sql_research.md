# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/views.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/views.sql`
- Purpose: bulk public prelude over intrinsic tables. Important symbols: `counter`, `slice`/`slices`/`instant`, `thread`, `process`, `args`, `perf_session`, Android logs/dumpstate/package tables, profiling tables, `machine`, `clock_snapshot`, SurfaceFlinger/WM/protolog views, and `_trace_import_logs`. Integration: this is the main typed SQL facade over trace-processor internals. Risks: many views are direct pass-throughs, some are explicitly experimental/private-ish, and `_trace_import_logs` depends on `stats` already existing and severity-name materialization being correct.
