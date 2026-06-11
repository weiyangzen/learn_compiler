# Research: sources/perfetto/src/trace_processor/plugins/structural_tree_partition/BUILD.gn

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/structural_tree_partition/BUILD.gn`
Purpose: build rule for the structural tree partition plugin plus generated table schema. Important config: `perfetto_tp_tables("tables")` from `tables.py`, source set deps on dataframe/plugin/sqlite/storage. Integration role: wires generator output into the aggregate function implementation. Risk: because the aggregate returns a table pointer/dataframe, generated schema and C++ insert ordering must match.
