# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/threads.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/threads.sql`
- Purpose: identify kernel threads for UI. Symbols: `_kernel_threads` uses `linux_kernel_threads` gated by `_is_linux_machine`; `_threads_with_kernel_flag` augments `thread` with `is_kernel_thread`. Integration: convenient classification layer for thread listings. Risk: explicitly Linux-only; non-Linux traces yield empty kernel-thread set.
