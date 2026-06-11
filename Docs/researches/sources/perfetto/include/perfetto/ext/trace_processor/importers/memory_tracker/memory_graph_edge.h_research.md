# Research: sources/perfetto/include/perfetto/ext/trace_processor/importers/memory_tracker/memory_graph_edge.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/trace_processor/importers/memory_tracker/memory_graph_edge.h`
Plain copyable DTO for raw ownership edges: `source`, `target`, `importance`, `overridable`. It depends only on `MemoryAllocatorNodeId` and export macros, and is used by raw graph containers before conversion into `GlobalNodeGraph::Edge`. Risk/study point: semantics of `importance` and `overridable` are not enforced here.
