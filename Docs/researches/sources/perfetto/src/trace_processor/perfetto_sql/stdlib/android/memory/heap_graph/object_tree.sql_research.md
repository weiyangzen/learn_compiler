# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/object_tree.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/object_tree.sql`
Purpose: computes cumulative object-tree sizes and exposes reference-centric aggregation macros. Key symbols: `_heap_graph_object_tree_aggregation`, `_heap_graph_object_references_agg`, `_heap_graph_incoming_references_agg`, `_heap_graph_outgoing_references_agg`; dependencies are `class_tree` and `graphs.scan`. Integration role: supports “what objects/references dominate this path hash set?” style inspection on top of the min-depth tree. Risks/study: cumulative metrics come from the shortest-path tree, not exact retention; the bottom-up scan is explicitly expensive.
