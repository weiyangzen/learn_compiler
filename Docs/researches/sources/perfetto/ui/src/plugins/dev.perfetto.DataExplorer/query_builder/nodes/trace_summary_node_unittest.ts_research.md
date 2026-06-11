# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/trace_summary_node_unittest.ts

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/trace_summary_node_unittest.ts`
- Purpose: validates `TraceSummaryNode` type/shape, input constraints, summary-spec assembly, and serialization triviality.
- Important symbols: `makeMetricsNode`, `makeConnectedMetricsNode`, tests for unique IDs, empty `finalCols`, input-type validation, multi-input bundling, and port-order preservation.
- Dependencies: `TraceSummaryNode`, `MetricsNode`, `NodeType`, and graph test helpers.
- Integration role: codifies that `TraceSummaryNode` is a non-SQL endpoint consuming only metrics nodes and translating them into ordered `metricTemplateSpec` entries.
- Risks highlighted: invalid child metrics cause parent validation failure, but tests do not inspect export modal behavior or embedded query-tree generation.
- Study notes: serialized state is intentionally `{}`, so all meaningful behavior lives in graph topology plus child-node attrs.
