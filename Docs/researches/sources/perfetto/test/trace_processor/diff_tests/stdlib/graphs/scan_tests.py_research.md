# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/graphs/scan_tests.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/graphs/scan_tests.py`
- Purpose/integration: tests the lower-level recursive graph primitives `_graph_scan!` and `_graph_aggregating_scan!`; the macro interface is important here because callers pass initial rows, state-key tuples, and the recursive SQL fragment using `$table`.
- Risks/study notes: non-aggregating scan intentionally preserves multiple paths/duplicates, while aggregating scan relies on caller aggregation (`MAX`, `MIN`, etc.); these tests document the difference better than prose would.
