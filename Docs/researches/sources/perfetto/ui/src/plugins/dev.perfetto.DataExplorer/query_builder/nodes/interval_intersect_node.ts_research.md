# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/interval_intersect_node.ts

Source group: `group-007595-7987addd0a90`
Grouped report: `Docs/researches/groups/group-007595-7987addd0a90_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/interval_intersect_node.ts`
- Purpose: `IntervalIntersectNode` intersects multiple interval-like inputs and exposes intersection plus per-input interval provenance columns.
- Important symbols/config: `IntervalIntersectNodeAttrs.partitionColumns` and `tsDurSource`; `inputNodesList` sorted from `secondaryInputs.connections`; `finalCols` logic that emits `ts`/`dur`, optional unsuffixed `id`, partition columns, unique non-duplicated payload columns, and per-input `id_N`/`ts_N`/`dur_N`.
- Dependencies: Mithril, generated `protos`, `StructuredQueryBuilder`, SQL type helpers (`PerfettoSqlTypes`, `typesEqual`, `perfettoSqlTypeToString`), UI widgets, `notifyNextNodes`, `getCommonColumns`, `NodeIssues`.
- Integration role: validates that at least two inputs exist and each supplies `id`/`ts`/`dur`; supports partition-by common columns and choosing whether top-level `id/ts/dur` come from the intersection or a specific input; emits structured query through `StructuredQueryBuilder.withIntervalIntersect(...)` plus `selectColumns` alias rewrites from `buildSelectColumns()`.
- Risks/study notes: duplicate non-core columns are dropped entirely rather than renamed. Partition columns with inconsistent types only warn to console and use the first input’s type. `cleanupPartitionColumns()` deliberately preserves invalid partition selections so validation can surface the error. `portNames` returns `Input ${portIndex}`, which is zero-based in code/UI labels here, unlike some other nodes.
