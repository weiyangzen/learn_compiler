# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/json_handler_unittest.ts

Source group: `group-007590-18066662f054`
Grouped report: `Docs/researches/groups/group-007590-18066662f054_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/json_handler_unittest.ts`
- Purpose: exhaustive Jest coverage for `serializeState`/`deserializeState` of Data Explorer graphs, including node attrs, graph topology, layouts, labels, groups, and backward-compatibility migrations.
- Important symbols/configuration: `registerCoreNodes()` is required up front so deserialization can resolve node types; `beforeEach` builds a minimal `Trace` and mock `SqlModules` with a single `slice` table and typed columns.
- Dependencies exercised: many concrete node classes (`TableSourceNode`, `SqlSourceNode`, `AggregationNode`, `JoinNode`, `UnionNode`, `GroupNode`, `FilterDuringNode`, `TimeRangeSourceNode`, etc.), graph helpers (`addConnection`, `removeConnection`, grouping helpers), `PerfettoSqlTypes`, and `Time`.
- Integration role: this file documents the serialization contract more clearly than implementation comments do. It verifies that connection metadata now lives at graph level (`primaryInputId`, `secondaryInputIds`) rather than inside node state, and that root node order is preserved across round-trips.
- Key behaviors under test: coordinate normalization for `nodeLayouts` and `labels`; restoration of primary and secondary inputs; preservation of aliased columns through downstream nodes; graph rewiring after connection removal; group-node inner graph persistence; legacy `NodeType.kMerge` compatibility; migration from legacy string SQL type names to structured `PerfettoSqlTypes`.
- Risks surfaced by tests: BigInt filter values are intentionally downgraded to `number`, with explicit precision-loss risk; compatibility burden is large because old saved graphs can contain multiple historical schemas; some tests manually mutate `nextNodes`/`primaryInput` to avoid `onPrevNodesUpdated`, so they validate serializer behavior more than full runtime wiring.
- Study notes: use this as the canonical checklist for adding a new node type to JSON handling. If a new node participates in multi-input wiring, labels, legacy migration, or grouping, this suite shows the expected coverage shape.
