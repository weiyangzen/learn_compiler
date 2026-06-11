# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/column_info.ts

Source group: `group-007591-9b529bd77b07`
Grouped report: `Docs/researches/groups/group-007591-9b529bd77b07_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/column_info.ts`
- Purpose: defines the canonical column metadata shape passed between nodes and utilities for deriving/normalizing it.
- Important symbols/configuration: `ColumnInfo`, `columnInfoFromSqlColumn`, `newColumnInfo`.
- Dependencies/integration: depends on `PerfettoSqlType` and `SqlColumn`; likely used broadly by source, join, modify, and chart nodes.
- Behavior: `columnInfoFromSqlColumn` copies SQL metadata into builder format; `newColumnInfo` resolves `alias ?? name` into the final visible name, clears `alias`, preserves type/description/checked, and carries `typeUserModified`.
- Risks: alias collapsing is destructive by design; downstream code must understand that once normalized, original source name is lost in `name`.
- Study notes: `typeUserModified` exists specifically to prevent upstream schema refreshes from clobbering user-edited types.
