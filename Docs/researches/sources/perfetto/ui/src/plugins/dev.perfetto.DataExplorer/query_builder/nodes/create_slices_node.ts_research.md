# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/create_slices_node.ts

Source group: `group-007594-ed34d123c962`
Grouped report: `Docs/researches/groups/group-007594-ed34d123c962_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/create_slices_node.ts`
- Purpose: two-input node that produces synthetic interval rows (`ts`, `dur`) from separate start/end sources, optionally deriving end timestamps from `ts + dur`.
- Important symbols: `CreateSlicesNodeAttrs` stores per-side mode/column config; `secondaryInputs` is fixed at exactly two ports named `Starts` and `Ends`; `autoSelectColumns()` picks timestamp/duration columns by type when only one candidate exists; `processInputQuery()` wraps a query with computed `ts + dur` via `withSelectColumns`.
- Dependencies: no primary input; uses `getSecondaryInput`, `columnInfoFromSqlColumn`, `StructuredQueryBuilder`, Mithril widgets, `PerfettoSqlTypes/typesEqual`, and generated `protos.PerfettoSqlStructuredQuery.ExperimentalCreateSlices`.
- Integration role: serves as a composition node that normalizes heterogeneous time representations into a canonical slice stream for downstream interval operations.
- Risks: validation checks column existence but not that user-selected columns still have timestamp/duration types; constructor defaults `startsTsColumn`/`endsTsColumn` to `'ts'`, so type-based auto-selection only triggers when callers explicitly pass empty values; computed alias names are fixed and could theoretically collide with existing columns.
- Study notes: output schema is deliberately fixed and discards source payload columns; `getStructuredQuery()` may wrap either or both inputs with synthetic select nodes identified as `${nodeId}_{starts|ends}_computed`.
