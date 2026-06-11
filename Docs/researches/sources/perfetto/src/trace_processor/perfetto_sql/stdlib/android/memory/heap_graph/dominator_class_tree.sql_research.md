# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/dominator_class_tree.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/dominator_class_tree.sql`
Purpose: builds a class-tree view over the dominator tree instead of the shortest-path tree. Key symbols: `_heap_graph_dominator_path_hashes`, `_heap_graph_dominator_path_hashes_aggregated`, `_heap_graph_dominator_class_tree`; dependencies are `helpers` and `raw_dominator_tree`. Integration role: supports retention/ownership-oriented class summaries. Risks/study: inherits all assumptions of the dominator tree and path-hash aggregation, including super-root handling and excluded-reference filtering.
