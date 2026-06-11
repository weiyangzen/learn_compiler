# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/graphs/search.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/graphs/search.sql`
Purpose: generic DFS/BFS reachability, next-sibling lookup, and weighted bounded DFS.

Important symbols/configuration: `graph_reachable_dfs` and `graph_reachable_bfs` wrap `__intrinsic_dfs` / `__intrinsic_bfs`; `graph_next_sibling` is a SQL window-function helper over `(node_parent_id, sort_key)`; `graph_reachable_weight_bounded_dfs` uses repeated-field based intrinsic traversal with root-specific target weights and floor/ceiling semantics.

Dependencies: graph tables with specific column names; intrinsic graph/search support.

Integration role: foundational traversal module used directly and by `graphs.hierarchy`.

Risks/study notes: comments again stress dense uint32-like IDs; weighted DFS creates temp tables to stabilize references, indicating intrinsic interface fragility; typo in comments says BFS in DFS section but implementation is clear.
