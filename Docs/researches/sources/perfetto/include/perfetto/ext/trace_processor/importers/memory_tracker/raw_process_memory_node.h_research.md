# Research: sources/perfetto/include/perfetto/ext/trace_processor/importers/memory_tracker/raw_process_memory_node.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/trace_processor/importers/memory_tracker/raw_process_memory_node.h`
Container for one process’s raw memory graph: name-indexed `allocator_nodes_`, source-id-indexed `allocator_nodes_edges_`, and a shared `LevelOfDetail`. It provides lookup by absolute name and move semantics for efficient assembly. Risk/study point: comments say edge map is indexed by source GUID, so multi-edge behavior depends on unseen construction rules and may be more constrained than a general adjacency list.
