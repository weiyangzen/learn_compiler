# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_node_unittest.ts

Source group: `group-007593-5c5d0f8b3fce`
Grouped report: `Docs/researches/groups/group-007593-5c5d0f8b3fce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_node_unittest.ts`
Purpose: targeted tests for `AddColumnsNode` query generation and join-modal apply-state logic.

Important symbols/configuration:
- Mock primary/secondary nodes emit small `PerfettoSqlStructuredQuery` tables and typed columns.
- `getStructuredQuery` tests cover:
  - computed-columns-only mode,
  - passthrough with no additions,
  - skipping invalid computed columns,
  - combining join-selected columns with computed expressions,
  - handling computed columns even when a secondary node exists but no join columns are selected,
  - propagation of referenced modules.
- `isApplyDisabled` tests cover empty join columns and missing selected columns.

Dependencies:
- `createMockNode`, `createColumnInfo`, and connection helpers from test utils; protobuf classes.

Integration role:
- Protects the key regression mentioned in comments: computed columns should not disappear when join columns are also configured.

Risks:
- Tests do not cover UI-heavy paths like `showArgsModal()` or `showFunctionModal()`.
- No direct coverage for alias collision logic, `finalCols` type inference, or `clone()` behavior.

Study notes:
- Good summary of intended query-builder semantics without needing full UI context.
