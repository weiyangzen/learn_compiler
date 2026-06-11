# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/filter_node.ts

Source group: `group-007595-7987addd0a90`
Grouped report: `Docs/researches/groups/group-007595-7987addd0a90_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/filter_node.ts`
- Purpose: `FilterNode` implements query-builder filtering in two modes: structured UI filters (`attrs.filters` + `filterOperator`) and freeform SQL `WHERE` clause (`sqlExpression`). It preserves upstream columns unchanged via `finalCols`.
- Important symbols/config: `FilterNodeAttrs`; constructor migration that reparses serialized string filter values with `parseFilterValue`; `isFilterValid()` now validates both filter shape and referenced column existence in `sourceCols`; `handleModeSwitch()`, `showSqlExpressionModal()`, `truncateSql()`.
- Dependencies: Mithril UI widgets, `UIFilter` helpers from `operations/filter`, `StructuredQueryBuilder`, generated `protos`, `NodeIssues`, modal/editor components, and upstream `QueryNode`/`NodeContext`.
- Integration role: acts as a pass-through node unless valid filters exist. `getStructuredQuery()` emits either `ExperimentalFilterGroup` from freeform SQL or `createExperimentalFiltersProto(...)` from structured filters; otherwise returns `StructuredQueryBuilder.passthrough(...)` to keep node ID/reference chain intact.
- Risks/study notes: validation only checks graph/input/column availability, not SQL syntax correctness in freeform mode. Invalid structured filters are silently excluded from details/query generation rather than hard-failing. `context.autoExecute` is toggled by mode, so execution behavior depends on UI state. Value rendering/editing stringifies arrays and scalars uniformly, which may deserve extra inspection if multi-value operators exist.
