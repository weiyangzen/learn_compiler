# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/interval_intersect_node_unittest.ts

Source group: `group-007595-7987addd0a90`
Grouped report: `Docs/researches/groups/group-007595-7987addd0a90_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/interval_intersect_node_unittest.ts`
- Purpose: broad coverage for interval intersection schema derivation, validation, cloning/serialization, downstream `ModifyColumnsNode` integration, and `tsDurSource` behavior.
- Important symbols/config: `makeIIN(...)` helper, `createMockIntervalNode`, `notifyNextNodes`, SQL type fixtures via `PerfettoSqlTypes`, and many assertions on `finalCols` names/types.
- Dependencies: `IntervalIntersectNode`, `ModifyColumnsNode`, `QueryNode`, graph/test utilities, SQL type helpers.
- Integration role: documents expected column layout and downstream propagation semantics, especially type stability for `ts`/`dur`, partition columns, and dynamic changes to `tsDurSource` or partition selection.
- Risks/study notes: tests explicitly accept undefined input nodes in some edge paths and expect graceful schema handling, so production code is intentionally tolerant in `finalCols` even if validation later fails. Several tests verify preservation of user-modified downstream types, indicating type propagation is a sensitive contract.
