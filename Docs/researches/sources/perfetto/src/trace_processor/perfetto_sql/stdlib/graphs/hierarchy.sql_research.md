# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/graphs/hierarchy.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/graphs/hierarchy.sql`
Purpose: tree ancestor reachability helper.

Important symbols/configuration: includes `graphs.search`; `_tree_reachable_ancestors_or_self(tree, start_nodes)` inverts tree edges (`id -> parent_id`) and delegates to `graph_reachable_dfs!`, returning ancestor IDs.

Dependencies: visible dependency on `graph_reachable_dfs!`.

Integration role: thin composition layer for tree-structured data.

Risks/study notes: assumes a proper tree shape; cycles in `parent_id` would break DFS semantics.
