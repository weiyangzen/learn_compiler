# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/modify_columns_utils.ts

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/modify_columns_utils.ts`
- Purpose: shared UI helper for selecting a column’s logical type, including simple scalar types, original ID type, and join-target types derived from loaded SQL modules.
- Important symbols: private `getTablesWithIdColumn(sqlModules)` scans tables for pure `id` columns whose source table matches the table definition; `renderTypeSelector` builds a `PopupMenu` of original ID type, `SIMPLE_TYPE_KINDS`, and `JOINID...` submenu entries.
- Dependencies: Mithril, `MenuItem`/`PopupMenu`, `PerfettoSqlType` utilities (`isIdType`, `typesEqual`, `perfettoSqlTypeToString`), `ColumnInfo`, and `SqlModules`.
- Integration role: used by `ModifyColumnsNode` to let users reinterpret column semantics for later UI/features that depend on type metadata.
- Risks: the helper snapshots `originalType` from `col.type`, so callers must pass the true original if they want restoration semantics; `JOINID` options depend entirely on `sqlModules` availability and current table metadata.
- Study notes: when no `sqlModules` are loaded, the submenu intentionally degrades to a disabled “Load a trace first” item rather than disappearing.
