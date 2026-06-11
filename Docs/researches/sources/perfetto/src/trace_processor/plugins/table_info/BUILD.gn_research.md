# Research: sources/perfetto/src/trace_processor/plugins/table_info/BUILD.gn

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/table_info/BUILD.gn`
Purpose: build rule for the table-info plugin and generated schema. Important config: depends on generated `tables.py` output plus dataframe/plugin/engine/storage layers. Integration role: exposes a metadata table function over registered dataframes. Risk: because it introspects dataframe specs, any core type expansion may require updates in the implementation switch.
