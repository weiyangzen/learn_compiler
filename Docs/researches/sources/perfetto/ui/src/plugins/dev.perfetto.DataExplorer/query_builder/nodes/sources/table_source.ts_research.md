# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/table_source.ts

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/table_source.ts`
- Purpose: source node backed by a runtime-selected SQL table from `SqlModules`, plus modal-based table selection helper.
- Important symbols: `TableSourceNodeAttrs.sqlTable`, `modalForTableSelection(sqlModules)`, `TableSelectionResult`, `TableSourceNode.sqlTable` runtime resolution, `finalCols` from table columns, `validate` requiring a selected/resolvable table, `getStructuredQuery` using `fromTable(name, includeKey, columnNames, nodeId)`.
- Dependencies: Mithril, `SqlModules`/`SqlTable`, `showModal`/`closeModal`/`redrawModal`, `TableList`, `TableDescription`, `StructuredQueryBuilder`, node-issue/doc/detail helpers.
- Integration role: standard library table entrypoint for the query graph; bridges UI table browsing with serialized graph state via `attrs.sqlTable` string.
- Risks: runtime `sqlTable` is resolved once in the constructor, so if `sqlModules` changes later the node will not self-refresh; multi-select table modal returns multiple results, but this file only defines the helper, not the graph-side fan-out behavior.
- Study notes: ctrl/meta-click enables modal multi-select, otherwise single-click immediately resolves and closes.
