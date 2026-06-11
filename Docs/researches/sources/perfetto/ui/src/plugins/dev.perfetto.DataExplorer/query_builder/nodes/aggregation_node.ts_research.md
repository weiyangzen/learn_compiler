# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/aggregation_node.ts

Source group: `group-007593-5c5d0f8b3fce`
Grouped report: `Docs/researches/groups/group-007593-5c5d0f8b3fce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/aggregation_node.ts`
Purpose: implements aggregation/group-by query-builder node, including UI editing, validation, output-column typing, protobuf conversion, and structured-query generation.

Important symbols/configuration:
- Serializable types:
  - `AggregationNodeAttrs` with `groupByColumns` and `aggregations`.
  - `Aggregation` with optional selected column, op, result name, percentile, and cached `isValid`.
- `finalCols` returns checked group-by columns plus only valid aggregation outputs; result names come from explicit `newColumnName` or `placeholderNewColumnName()`.
- `updateGroupByColumns()` refreshes selectable group-by columns from upstream `finalCols`, preserving checked state and retaining missing checked columns as placeholders.
- `validate()` checks:
  - primary input exists and validates,
  - checked group-by columns still exist upstream,
  - at least one checked group-by or valid aggregation exists,
  - no duplicate output names across group-by and aggregation results.
- UI:
  - `renderGroupBySection()` uses `OutlinedMultiSelect`.
  - `renderAggregationsList()` uses `InlineEditList`.
  - `renderAggregationFormControls()` dynamically shows op selector, optional column selector, percentile input, and result-name field.
- Query generation:
  - `getStructuredQuery()` builds `AggregationSpec[]`, maps UI `COUNT(*)` to proto `COUNT`, calls `StructuredQueryBuilder.withGroupBy()`, then overwrites `sq.selectColumns` to exactly match group-by columns plus aggregate result names.
- Serialization helpers:
  - `deserializeState()` migrates legacy `COUNT_ALL` to `COUNT(*)`.
  - `createGroupByProto()`, `GroupByAggregationAttrsToProto()`, `stringToAggregateOp()`.
- Type/validation helpers:
  - `validateAggregation()`,
  - `placeholderNewColumnName()`,
  - `getAggregationResultType()` preserves input type for `SUM/MIN/MAX`, returns `DOUBLE` for mean/median/weighted mean/percentile, `INT` for count-family ops.
- `AGGREGATION_OPS` enumerates supported UI operations.

Dependencies:
- Query-node infrastructure, protobufs, SQL type constants, `StructuredQueryBuilder`, `isColumnValidForAggregation`, UI widgets, and `NodeIssues`.

Integration role:
- Converts visual aggregation configuration into typed output columns and protobuf group-by specs, and serves as the source of truth for aggregation validity.

Risks:
- `agg.isValid` is mutable cached state; UI and query generation both rewrite it, so consumers must not treat it as authoritative without revalidation.
- Column selector sources from `this.attrs.groupByColumns`, which is really the upstream-column catalog, not just checked columns; naming is slightly misleading.
- `validateAggregation()` does not enforce result-column identifier syntax, only structural/type validity.
- `getStructuredQuery()` always rewrites `selectColumns`; that is intentional here but easy to break if upstream builder behavior changes.
- `stringToAggregateOp()` throws on unknown strings, so invalid persisted ops can fail hard unless caught by migration/validation paths.

Study notes:
- Read this as two layers: UI/editor state management and structured-query/proto translation.
- `COUNT(*)` is explicitly a UI-only spelling that maps to proto `COUNT` with no column.
