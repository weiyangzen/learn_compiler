# Research: sources/perfetto/src/trace_processor/plugins/table_info/table_info.cc

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/table_info/table_info.cc`
Purpose: implements `perfetto_table_info(table_name)` as a static table function that reports column metadata. Important symbols: `GetColInfoRows`, `TableInfo` cursor, `PerfettoTableInfoTable`, and `TableInfoPlugin`. Dependencies include dataframe specs/type indices, `PerfettoSqlConnection::GetDataframeOrNull`, generated table schema, and `StringPool`. Integration role: SQL-visible schema introspection for Perfetto-native tables/dataframes. Risks: storage-type switch is hardcoded to known types and `PERFETTO_FATAL`s on unknown types; function rejects non-string arg and missing tables as SQL errors. Study notes: `nullable` and `sorted` are emitted as enum indices, not human-readable names; hidden `table_name` column is filled for each returned row.
