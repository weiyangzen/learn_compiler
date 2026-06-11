# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/computed_column_components.ts

Source group: `group-007593-5c5d0f8b3fce`
Grouped report: `Docs/researches/groups/group-007593-5c5d0f8b3fce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/computed_column_components.ts`
Purpose: reusable Mithril editors for CASE-based computed columns: switch-style and if/else-style.

Important symbols/configuration:
- `SwitchComponent`:
  - Requires `column.type === 'switch'`.
  - Lets user select `switchOn` column, toggle `useGlob` for string columns, manage `cases`, and set `defaultValue`.
  - `updateExpression()` compiles state into SQL `CASE WHEN <switchOn> <op> <when> THEN <then> ... ELSE ... END`, where `<op>` is `=` or `GLOB`.
- `IfComponent`:
  - Requires `column.type === 'if'`.
  - Manages ordered `clauses` and optional `elseValue`.
  - `updateExpression()` compiles into `CASE WHEN <if> THEN <then> ... ELSE ... END`.
- Both use `OutlinedField`, `FormListItem`, and `AddItemPlaceholder`; `SwitchComponent` also uses shared `Switch`.

Dependencies:
- Mithril, shared form widgets, `ColumnInfo`, and `NewColumn`.

Integration role:
- Embedded by `AddColumnsNode.renderComputedColumn()` for modal editing of switch/if computed columns.

Risks:
- SQL fragments are assembled from raw user-entered strings with no quoting or syntax checks.
- `IfComponent`’s UI hides “Add ELSE IF” after an ELSE exists, preventing further clause growth once else is introduced.
- `SwitchComponent` compares using raw `when` text; callers/users must include appropriate SQL literals or patterns themselves.

Study notes:
- These components treat `expression` as a derived field; edits mutate the passed `NewColumn` object in place and notify via `onchange()`.
