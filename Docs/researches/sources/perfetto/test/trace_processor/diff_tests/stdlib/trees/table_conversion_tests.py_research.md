# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/trees/table_conversion_tests.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/trees/table_conversion_tests.py`
Purpose: tests round-tripping between regular tables and Perfetto’s internal tree representation. Important symbols are `_tree_from_table!`, `_tree_to_table!`, synthetic `CREATE PERFETTO TABLE input_tree AS ...`, and exposed structural columns `_tree_id` / `_tree_parent_id`. Dependencies are `std.trees.table_conversion` and a placeholder trace (`counters.json`) only to satisfy the harness. Integration role is foundational coverage for tree modules, proving that integer and string payload columns and multi-root forests survive conversion. Risks/study notes: round-trip IDs are rebuilt into dense internal IDs, so consumers must distinguish original `id` from `_tree_id`.
