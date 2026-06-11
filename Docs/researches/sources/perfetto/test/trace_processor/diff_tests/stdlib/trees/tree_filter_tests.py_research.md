# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/trees/tree_filter_tests.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/trees/tree_filter_tests.py`
Purpose: behavioral spec for `_tree_filter` and its constraint DSL. Important symbols are `_tree_where`, `_tree_constraint`, chained `_tree_filter(...)` calls, and examples covering leaf removal, root promotion, intermediate-node reparenting, multi-constraint AND logic, and a regression on deep-copying constraint values built from expressions like `printf(...)`. Dependencies are `std.trees.table_conversion` plus `std.trees.filter`. Integration role is critical because filtering mutates tree structure, not just row selection, and later tree operations rely on that repaired topology. Risks/study notes: comments explicitly define intended reparenting semantics; the final regression test documents a prior SQLite register lifetime bug.
