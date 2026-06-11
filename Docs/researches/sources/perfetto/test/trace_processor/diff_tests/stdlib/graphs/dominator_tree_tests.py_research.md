# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/graphs/dominator_tree_tests.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/graphs/dominator_tree_tests.py`
- Purpose/integration: validates `graphs.dominator_tree` via `graph_dominator_tree!` on empty graphs, chains, self-loops, unreachable predecessors, forests, and the classic Lengauer-Tarjan example; uses `unicode`/`char` conversion to make graph structure human-readable.
- Risks/study notes: root handling (`dominator_node_id = NULL`) and exclusion of unreachable nodes are explicit contracts here; parent choice on dense graphs is order-sensitive and intentionally pinned by CSV goldens.
