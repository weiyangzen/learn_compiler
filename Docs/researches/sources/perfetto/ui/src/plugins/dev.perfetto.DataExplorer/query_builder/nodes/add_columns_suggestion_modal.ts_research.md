# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_suggestion_modal.ts

Source group: `group-007593-5c5d0f8b3fce`
Grouped report: `Docs/researches/groups/group-007593-5c5d0f8b3fce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_suggestion_modal.ts`
Purpose: Mithril component for the guided join-suggestion modal shown before a secondary input is connected.

Important symbols/configuration:
- `AddColumnsSuggestionModalAttrs` supplies suggested join targets, selected table/columns, alias map, and callbacks for selection/alias updates.
- `oncreate()` auto-selects the table when exactly one suggestion exists.
- `view()` handles three states:
  - no suggestions: informational fallback,
  - selectable table list / readonly single-table display,
  - join-source card plus side info panel.
- Uses `columnInfoFromSqlColumn()` to adapt table metadata into `ColumnInfo` with `checked` and `alias`.
- Displays:
  - info callout when a table is selected but no columns are chosen,
  - issue list for duplicate/conflicting selected aliases.

Dependencies:
- Mithril and shared widgets (`Select`, `Callout`, `Form`, `FormSection`).
- Query-builder widgets like `JoinSourceCard`, `TableDescription`, `ResultsPanelEmptyState`, `IssueList`, `OutlinedFieldReadOnly`.
- SQL schema types `SqlTable` / `SqlColumn`.

Integration role:
- Pure presentation layer consumed by `AddColumnsNode.renderSuggestionMode()`.

Risks:
- Auto-selection occurs in `oncreate()` only; later prop changes to a single-suggestion state would not auto-select.
- Conflict display is selection-based only; user can still type aliases that become conflicting until higher-level apply disabling blocks submission.

Study notes:
- The component keeps join-column choice fixed in suggestion mode; the target column comes from `joinid` metadata.
