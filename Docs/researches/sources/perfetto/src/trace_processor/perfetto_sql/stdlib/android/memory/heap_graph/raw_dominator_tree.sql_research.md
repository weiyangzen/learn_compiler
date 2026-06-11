# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/raw_dominator_tree.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/raw_dominator_tree.sql`
Purpose: computes the immediate-dominator relation for reachable heap objects, adding a synthetic super-root. Key symbols: `_heap_graph_super_root_fn`, `_raw_heap_graph_dominator_tree`, index `_raw_heap_graph_dominator_tree_idom_id_idx`; dependencies are `excluded_refs` and `graphs.dominator_tree`. Integration role: this is the low-level dominator backbone used by dominator summaries and class aggregations. Risks/study: only reachable nodes and non-excluded refs participate; root objects are attached to a fake node then normalized back to `NULL`.
