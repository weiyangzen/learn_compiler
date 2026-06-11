# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/graphs/search_tests.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/graphs/search_tests.py`
- Purpose/integration: covers graph traversal utilities in `graphs.search`: `graph_reachable_dfs!`, `graph_reachable_bfs!`, `graph_next_sibling!`, and `graph_reachable_weight_bounded_dfs!`, including absent roots, mixed roots, sibling ordering via `sort_key`, and weighted reachability modes.
- Risks/study notes: traversal parent selection is part of the public contract and can change if implementation order changes; the weighted DFS tests are especially useful for understanding the threshold mode argument (`1` vs `0`) without reading the module body.
