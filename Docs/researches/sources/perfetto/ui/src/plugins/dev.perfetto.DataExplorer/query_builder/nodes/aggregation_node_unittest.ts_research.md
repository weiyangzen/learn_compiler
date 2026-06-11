# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/aggregation_node_unittest.ts

Source group: `group-007593-5c5d0f8b3fce`
Grouped report: `Docs/researches/groups/group-007593-5c5d0f8b3fce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/aggregation_node_unittest.ts`
Purpose: broad unit coverage for aggregation placeholders, validation semantics, serialization/deserialization behavior, node validation, and output type propagation.

Important symbols/configuration:
- Tests verify placeholder naming for multiple ops including `COUNT(*)`, `PERCENTILE`, `MEDIAN`, and incomplete aggregations.
- Validation tests cover percentile bounds/requirements and column requirements for non-count ops.
- Serialization/deserialization tests confirm state shape preservation and legacy `COUNT_ALL` migration.
- Node validation tests cover:
  - group-by only,
  - aggregations only,
  - both together,
  - missing input,
  - missing upstream columns,
  - invalid aggregations.
- Type propagation tests assert result `PerfettoSqlType` for count/int-preserving/double-returning operations and preservation of checked group-by column types.

Dependencies:
- Shared test helpers and `PerfettoSqlTypes`.

Integration role:
- Documents the intended contract of `AggregationNode`, especially output type semantics and legacy-state migration.

Risks:
- Several “validation” tests manually simulate validity logic instead of calling `validateAggregation()` or `node.validate()`, so they can drift from production behavior.
- Serialization tests mostly inspect in-memory attrs, not actual proto output.

Study notes:
- The type-propagation tests are especially useful when changing aggregation ops or SQL type rules.
