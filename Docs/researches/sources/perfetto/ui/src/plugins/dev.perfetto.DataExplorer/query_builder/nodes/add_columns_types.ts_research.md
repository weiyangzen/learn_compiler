# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_types.ts

Source group: `group-007593-5c5d0f8b3fce`
Grouped report: `Docs/researches/groups/group-007593-5c5d0f8b3fce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_types.ts`
Purpose: shared type definitions for add-columns state and serialization.

Important symbols/configuration:
- `IfClause`, `SwitchCase`: building blocks for CASE-based computed columns.
- `FunctionArgBinding`: maps function arg name to either a source column or custom expression, with `isCustomExpression` flag.
- `NewColumn`: union-like shape for plain expressions plus `switch`, `if`, and `function` computed columns; also stores `module`, function metadata, and persisted `sqlType`.
- `AddColumnsNodeAttrs`: serializable node state for join selection, guided suggestions, alias/type overrides, guided-connection flag, and computed columns.

Dependencies:
- `PerfettoSqlType`.

Integration role:
- Shared contract across `AddColumnsNode`, function modal helpers, and switch/if UI components.

Risks:
- `NewColumn.type` is optional, so plain expressions are distinguished by absence rather than an explicit discriminator.
- `columnAliases` / `suggestionAliases` / `columnTypes` are keyed only by column name, which can be limiting if duplicate names appear in different suggested tables.

Study notes:
- This is the schema to track when reviewing serialization/deserialization compatibility for the add-columns node.
