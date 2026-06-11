# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/modify_columns_node_unittest.ts

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/modify_columns_node_unittest.ts`
- Purpose: verifies `ModifyColumnsNode` state semantics, especially validation, serialization shape, `finalCols`, upstream refresh preservation, and clone correctness.
- Important symbols: helper `createModifyColumnsNodeWithInput`; tests for duplicate-name detection, alias handling, `typeUserModified` preservation, and clone deep-copy behavior.
- Dependencies: `ModifyColumnsNode`, query-node test helpers, and `PerfettoSqlTypes`.
- Integration role: locks in the intended contract that this node preserves user customizations across graph rewiring and does not rewrite internal column identity during cloning.
- Risks highlighted: graph rewrites are expected to preserve user-set types/aliases/checked state; regressions here would silently corrupt downstream schemas. Tests do not inspect emitted structured queries, so SQL-generation regressions could slip through.
- Study notes: several tests intentionally bypass `onPrevNodesUpdated` during connection to keep explicit test state, implying real graph wiring normally auto-populates `selectedColumns`.
