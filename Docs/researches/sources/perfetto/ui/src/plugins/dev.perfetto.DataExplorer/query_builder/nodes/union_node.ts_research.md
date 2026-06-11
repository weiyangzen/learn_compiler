# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/union_node.ts

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/union_node.ts`
- Purpose: multi-input node that intersects schemas across inputs and emits a `UNION ALL` over selected common columns.
- Important symbols: `UnionNodeAttrs.selectedColumns`, `secondaryInputs` min 2/unbounded, `inputNodesList` sorted by port, `getCommonColumns()`, `onPrevNodesUpdated()` preserving checked state, `validate()` for disconnected/insufficient inputs and common-schema presence, `getStructuredQuery()` wrapping each input with `withSelectColumns` before `withUnion(..., true, nodeId)`.
- Dependencies: Mithril, `notifyNextNodes`, `ColumnInfo` helpers, `NodeIssues`, `StructuredQueryBuilder`, `ColumnSelector`, `Callout`, and doc/detail widgets.
- Integration role: schema-alignment operator for stacking rows from heterogenous-but-overlapping sources; also overrides `context.onchange` to notify downstream nodes when its own configuration changes.
- Risks: common-column matching is by name only, not type compatibility; this can produce unions across semantically incompatible columns if names collide. The constructor rewrites `context.onchange`, so shared-context assumptions could be subtle if reused elsewhere.
- Study notes: unlike SQL `UNION`, this always chooses `UNION ALL` (`useUnionAll = true`), so deduplication is intentionally not performed.
