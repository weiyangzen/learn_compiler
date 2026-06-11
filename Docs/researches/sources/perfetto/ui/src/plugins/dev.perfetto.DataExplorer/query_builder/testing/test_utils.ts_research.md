# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/testing/test_utils.ts

Source group: `group-007597-7acd75cba211`
Grouped report: `Docs/researches/groups/group-007597-7acd75cba211_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/testing/test_utils.ts`
- Purpose: shared factories/assertion helpers for Data Explorer query-builder tests.
- Important symbols: `createMockNode`; `createMockSourceNode`; `createMockIntervalNode`; `createColumnInfo`; `createColumnInfoWithType`; `STANDARD_TABLE_COLUMNS`; `INTERVAL_COLUMNS`; `SLICE_COLUMNS`; `connectNodes`; `connectSecondary`; `initializeNodeChain`; `expectColumnNames`; `expectValidationError`; `createNodeIssues`; `createMockStructuredQuery`.
- Dependencies: `QueryNode`/`NodeType`/`SecondaryInputSpec`, `ColumnInfo`, `NodeDetailsAttrs`, `NodeIssues`, protobufs, Perfetto SQL type definitions.
- Integration role: reduces duplication in node/unit tests by standardizing mock node construction, graph wiring, common schema fixtures, and issue assertions.
- Risks: mock nodes are intentionally shallow and may not reflect production node side effects; `clone()` reuses the original options snapshot rather than live node mutations; `createColumnInfo()` only handles simple kinds, so richer type cases must use `createColumnInfoWithType()`.
- Study notes: helpers are organized by concern and make the intended test patterns explicit, especially around node graph wiring and validation issue inspection.
