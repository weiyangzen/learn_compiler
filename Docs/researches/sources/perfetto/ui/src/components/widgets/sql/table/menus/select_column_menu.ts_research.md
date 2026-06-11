# Research: sources/perfetto/ui/src/components/widgets/sql/table/menus/select_column_menu.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/table/menus/select_column_menu.ts`
- Purpose: Mithril popup menu for adding/selecting SQL table columns, including async-loaded column lists, nested derived-column submenus, and optional per-column nested actions.
- Important symbols: `SelectColumnMenuAttrs` supports static or async `columns`, `primaryColumn`, `existingColumnIds`, `onColumnSelected`, and `columnMenu`; `onColumnSelectedClickHandler` preserves popup for mod-click multi-add; `SelectColumnMenuImpl` freezes popup size after first layout to avoid flicker; `SelectColumnMenu` owns search state and async column resolution.
- Dependencies/integration: builds `ListColumnsContext` from `filters`, `trace`, and `getSqlQuery`; uses `tableColumnId` to suppress already-selected columns except expandable derived columns; integrates with `MenuItem`, `TextInput`, `Spinner`, hotkey helpers, and recursive `SelectColumnMenu` nesting.
- Risks/study notes: async load is constructor-driven and has no cancellation/staleness guard; `uuidv4()` is regenerated every render so Enter-to-select relies on current DOM IDs; filtering is case-insensitive label matching only; derived columns bypass duplicate filtering because they are expanded rather than directly selected.
