# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/with_context.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/with_context.sql`
- Purpose: context-rich slice views. Symbols: `thread_slice`, `process_slice`, `thread_or_process_slice`; joins slice rows to thread/process tracks and entities. Integration: foundational convenience layer for many higher-level slice/viz modules. Risks: `thread_or_process_slice` uses `UNION ALL`, so callers must know whether they want only thread slices or both thread/process slices.
