# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/dominator_tree.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/dominator_tree.sql`
Purpose: computes dominated subtree sizes/counts and depth for each reachable heap object. Key symbols: `_heap_graph_dominator_tree_bottom_up_scan`, `_heap_graph_dominator_tree_top_down_scan`, `heap_graph_dominator_tree`; dependencies are `graphs.scan` and `raw_dominator_tree`. Integration role: this is the main object-level retained-memory surface used by higher-level heap aggregation modules. Risks/study: only reachable objects participate, and root objects are depth 1 after super-root normalization.
