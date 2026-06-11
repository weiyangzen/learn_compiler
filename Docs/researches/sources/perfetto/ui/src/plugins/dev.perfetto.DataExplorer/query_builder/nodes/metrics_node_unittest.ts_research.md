# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/metrics_node_unittest.ts

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/metrics_node_unittest.ts`
- Purpose: executable contract for `MetricsNode` and `parseMetricBundleForValue`; it defines the expected lifecycle for metric-node validation, structured-query/spec generation, state migration, cloning, and proto result parsing.
- Important symbols: local helpers `makeState`, `makeValueCol`, `makeConnected`, `makeSpecNode`; test coverage for `getDimensions`, `validate`, `onPrevNodesUpdated`, `getStructuredQuery`, `getMetricTemplateSpec`, `deserializeState`, `clone`, `nodeDetails`, `nodeSpecificModify`; proto helper `buildTestProto`.
- Dependencies: `MetricsNode`/`parseMetricBundleForValue`, `NodeType`, query-builder test utilities, `isColumnDef`, and generated `protos.TraceMetricV2Spec`/`TraceSummary` types.
- Integration role: documents that `MetricsNode` sits on top of a prior query node, consumes numeric value columns plus non-value dimensions, emits both a structured query and a metric-template proto, and participates in trace-summary export/import flows.
- Risks/behavioral edges surfaced by tests: migration from multiple legacy serialized formats (`metricId`, `valueColumn`, `values[]`), pruning stale/non-numeric value columns on upstream schema changes, custom-unit enforcement for `CUSTOM`, and multi-value metric handling. Duplicate prefixes and cross-node summary concerns are not covered here; those are delegated to `TraceSummaryNode` tests.
- Study notes: the parser tests show one summary bundle can represent multiple value columns but `parseMetricBundleForValue` extracts one value index at a time, constructing a per-metric schema with text dimensions and one quantitative measure.
