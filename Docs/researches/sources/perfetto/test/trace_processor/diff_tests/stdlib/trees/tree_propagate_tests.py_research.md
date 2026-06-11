# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/trees/tree_propagate_tests.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/trees/tree_propagate_tests.py`
Purpose: tests `_tree_propagate_down`, which computes derived columns along parent-to-child paths. Important symbols are aggregation specs passed as strings such as `'SUM(ones) AS depth'`, `'MAX(prio) AS max_prio'`, `'MIN(val) AS min_val'`, `'FIRST(val) AS first_val'`, and `'LAST(val) AS last_val'`, plus chaining with filtering and repeated propagation. Dependencies are `std.trees.table_conversion`, `std.trees.propagate`, and sometimes `std.trees.filter`. Integration role is to define path-aggregation semantics over both single-root trees and forests, and to prove propagated columns can feed later propagation/filter stages. Risks/study notes: `FIRST` and `LAST` here are tree-path aggregations, not SQL window functions; tests show that forest roots propagate independently.
