# Research: sources/perfetto/include/perfetto/ext/trace_processor/importers/memory_tracker/graph.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/trace_processor/importers/memory_tracker/graph.h`
Declares the processed memory ownership graph arena: `GlobalNodeGraph`, nested `Process`, `Node`, `Edge`, and DFS iterator helpers. Key data includes `nodes_by_id_`, path-indexed children, entry maps, ownership edges, and many coefficients/sub-size fields that later processing populates. Integration role is the normalized graph representation consumed by memory-tracker algorithms; risks are raw-pointer internal relationships, path/name uniqueness assumptions, and subtle traversal semantics between tree parentage and ownership edges.
