# Research: sources/perfetto/ui/src/trace_processor/dataset.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/trace_processor/dataset.ts`
- Purpose: Defines a composable dataset abstraction over Trace Processor SQL, including source datasets, unions, schema compatibility, join/select optimization, and lineage-tracking unions.
- Important symbols/config: `Dataset` interface; `SourceDataset` with `src`, `schema`, `filter`, `select`, `joins`; `UnionDataset.create`; `UnionDatasetWithLineage.create`; helpers `mergeFilters`, `getJoinSignature`, `indent`; `MAX_SUBQUERIES_PER_UNION = 500`.
- Dependencies/integration/risk: Depends on `query_result` type lattice (`NUM`, `UNKNOWN`, `checkExtends`, `unionTypes`) and `sqlValueToSqliteString`. Key risks: `mergeFilters` assumes same filter column within a merged source group, lineage reduces possibly multiple partition columns to a single `__partition`, and join omission only understands `unique` plus explicit `select.join` references.
