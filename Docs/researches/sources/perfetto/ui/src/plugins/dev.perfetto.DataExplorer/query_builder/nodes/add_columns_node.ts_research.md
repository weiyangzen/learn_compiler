# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_node.ts

Source group: `group-007593-5c5d0f8b3fce`
Grouped report: `Docs/researches/groups/group-007593-5c5d0f8b3fce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_node.ts`
Purpose: implements the `Add Columns` query-builder node, covering joins from another source plus computed columns from expressions, switch/if logic, args extraction, and stdlib function application.

Important symbols/configuration:
- Constructor normalizes `AddColumnsNodeAttrs`, establishes one secondary input port named `Table`, and defaults `autoExecute` to `true`.
- `finalCols` merges:
  - primary/source columns,
  - selected join columns from `rightNode` with alias/type overrides,
  - valid computed columns, preserving `sqlType` if stored or inferring from simple source-column references, else defaulting to `INT`.
- `getColumnNameError()` enforces identifier shape `[A-Za-z0-9_]` and detects collisions against source, joined, and computed columns.
- Join helpers:
  - `getJoinSuggestions()` inspects source column types for `joinid` with source table/column metadata.
  - `getTableColumns()` / private `getTable()`.
  - `isApplyDisabled()` and `getJoinColumnErrors()` gate modal submission and alias conflicts.
- Args extraction:
  - `getArgSetIdColumns()` finds `arg_set_id` typed columns.
  - `fetchAvailableArgKeys()` queries the trace engine against the materialized primary-input table and `args` table.
- Modal flows:
  - `showJoinModal()`, `showComputedColumnModal()`, `showArgsModal()`, `showFunctionModal()`.
  - Function modal delegates most state/validation/serialization to `add_columns_function_modal.ts`.
- Rendering:
  - `nodeSpecificModify()` exposes action buttons.
  - `renderAddedColumnsList()` / `renderJoinedColumnsRow()` / `renderComputedColumnListItem()`.
  - `renderSuggestionMode()` and `renderJoinConfiguration()` split guided join vs connected-node configuration.
  - `renderComputedColumn()` chooses expression vs switch vs if editor.
- Query generation:
  - `validate()` ensures upstream validity and join-column presence when a right node exists.
  - `getStructuredQuery()` emits either passthrough, `withSelectColumns`, or `withAddColumnsAndExpressions`, collecting `referencedModule` values from computed columns.

Dependencies:
- Core query-node infrastructure, `StructuredQueryBuilder`, protobuf types, trace engine access, SQL type utilities.
- Extensive Mithril/shared widget usage.
- Helper components/modules: join/configuration/suggestion modals, switch/if components, function modal helpers, type selector, node docs.

Integration role:
- Central orchestration point for multiple add-column strategies and for converting UI state into structured SQL-query protobufs.

Risks:
- `createFunctionModalState()` edit restore is name-based only, and `showFunctionModal()` force-unwraps `this.context.sqlModules!`; missing module metadata would break function selection flow.
- `showArgsModal()` and function/custom-expression paths accept raw SQL fragments; correctness and safety depend on later query builder/engine semantics.
- `finalCols` mutates `col.sqlType` when inferring from a simple source reference, so read access has side effects.
- `clone()` shallow-copies `suggestionSelections` object values; inner arrays are shared.
- `renderComputedColumnListItem()` removes computed columns via in-place `splice`, unlike most immutable updates.
- `validate()` does not reject duplicate names or invalid computed expressions directly; invalid computed columns are mostly skipped during query construction.

Study notes:
- This file is the behavioral hub for add-column features; read alongside `add_columns_types.ts`, `computed_column_components.ts`, and `add_columns_function_modal.ts`.
- Structured-query generation deliberately keeps passthrough nodes in the chain even when they add nothing.
