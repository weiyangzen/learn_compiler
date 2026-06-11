# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/memory.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/memory.sql`
- Purpose: expose heap graph and memory snapshot structures. Symbols include `heap_graph_class/object/object_data/reference/primitive`, `memory_snapshot`, `process_memory_snapshot`, `memory_snapshot_node`, and `memory_snapshot_edge`. Integration: thin typed wrappers around intrinsic heap/memory-profiler data, enabling downstream graph or snapshot analysis. Risks/study notes: most semantics live in producer/intrinsic code; nullable linkage fields (`object_data_id`, `parent_node_id`, etc.) are expected and must be handled carefully.
