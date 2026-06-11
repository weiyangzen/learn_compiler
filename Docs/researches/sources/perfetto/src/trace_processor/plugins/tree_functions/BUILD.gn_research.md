# Research: sources/perfetto/src/trace_processor/plugins/tree_functions/BUILD.gn

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/tree_functions/BUILD.gn`
Purpose: build rule for tree transformation helpers plus generated generic tree table schema. Important config: `perfetto_tp_tables("tables")`, source set with conversion/filter/propagate units, deps on `core/tree`, dataframe, plugin, SQLite, and owned SQL value utilities. Integration role: bundles a mini tree-processing pipeline for SQL macros. Risk: no tests are visible, despite significant pointer-passing and transformation behavior.
