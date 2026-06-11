# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/graphs/dominator_tree.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/graphs/dominator_tree.sql`
Purpose: public macro for computing dominator trees over directed graphs.

Important symbols/configuration: `graph_dominator_tree(graph_table, root_node_id)` wraps intrinsic `__intrinsic_dominator_tree` and binds output columns `node_id`, `dominator_node_id`.

Dependencies: input graph must expose `source_node_id`, `dest_node_id`; relies on intrinsic implementation and dense uint32-like IDs.

Integration role: generic graph-analysis building block, with heap-graph example in comments.

Risks/study notes: requires a single root-reachable connected component; violating density/connectivity assumptions can cause undefined behavior or huge allocations.
