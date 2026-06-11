# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/metrics_node.ts

Source group: `group-007595-7987addd0a90`
Grouped report: `Docs/researches/groups/group-007595-7987addd0a90_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/metrics_node.ts`
- Purpose: `MetricsNode` configures trace-metric template generation from an input query by partitioning available columns into dimensions and numeric value columns, plus metadata such as units/polarity/display text.
- Important symbols/config: `MetricsNodeAttrs` (`metricIdPrefix`, `valueColumns`, `dimensionConfigs`, `dimensionUniqueness`); `ValueColumnConfig`; transient `availableColumns`, expansion state, and drag/drop state. `isMetricsValueType()` allows numeric or unresolved types; `sqlTypeToDimensionType()` maps SQL types to metric dimension enums.
- Dependencies: Mithril, generated `protos`, `ColumnInfo` helpers, `NodeIssues`, shared widgets/buttons/icons, enum-option helpers, `showMetricsExportModal`, SQL type utilities, `assertUnreachable`, `classNames`.
- Integration role: `onPrevNodesUpdated()` derives `availableColumns` from upstream schema and prunes invalid/non-numeric value columns once types are known. UI supports drag/drop or select-to-add from dimensions to values, per-column metric metadata, and export via `getMetricTemplateSpec()`. `getStructuredQuery()` is a passthrough-like wrapper with `innerQueryId = primaryInput.nodeId`; the real metrics-specific artifact is `TraceMetricV2TemplateSpec`.
- Risks/study notes: validation requires non-empty `metricIdPrefix`, at least one value column, existing/numeric value columns, and non-empty `customUnit` when `unit === 'CUSTOM'`. Dimension columns are implicitly “everything not in valueColumns”, so reclassification is stateful and order-sensitive. `deserializeState()` contains migrations from older single-value and `metricId` formats, which is important for stored graph compatibility. Cloning intentionally creates a fresh partial context rather than sharing all context fields.
