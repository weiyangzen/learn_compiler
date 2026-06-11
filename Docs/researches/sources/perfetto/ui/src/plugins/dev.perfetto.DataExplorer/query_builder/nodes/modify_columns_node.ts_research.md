# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/modify_columns_node.ts

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/modify_columns_node.ts`
- Purpose: query-builder node that selects, reorders, renames, and optionally re-types columns from its primary input.
- Important symbols: `ModifyColumnsNodeAttrs.selectedColumns`; `finalCols` applies `checked` filtering and alias projection; `onPrevNodesUpdated` refreshes from upstream while preserving `checked`, `alias`, and user-modified type; `validate` rejects missing input, duplicate output names, and empty selections; `nodeSpecificModify` renders `ColumnSelector`, alias `TextInput`, and `renderTypeSelector`; `getStructuredQuery` emits passthrough unless any deselection/alias exists.
- Dependencies: Mithril, `QueryNode`/`NodeContext`, `ColumnInfo`, `PerfettoSqlType`, `StructuredQueryBuilder`, `ColumnSelector`, node-detail/doc widgets, `renderTypeSelector`, and `NodeIssues`.
- Integration role: schema-shaping node between sources/operations and downstream consumers; its `finalCols` is the authoritative downstream schema, while `getStructuredQuery` only changes SQL when user-visible column modifications exist.
- Risks: `getStructuredQuery` ignores type overrides entirely, so type edits appear UI/schema-facing rather than SQL-facing; validation only checks duplicate trimmed aliases among checked columns, not SQL keyword conflicts; `onPrevNodesUpdated` matches old columns only by original `name`, so upstream renames effectively reset local customizations.
- Study notes: `finalCols` clears aliases in emitted schema after applying them to `name`, which is important for downstream nodes expecting finalized names instead of rename metadata.
