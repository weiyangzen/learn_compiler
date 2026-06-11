# Research: sources/perfetto/ui/src/components/widgets/sql/table/sql_table.scss

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/table/sql_table.scss`
- Purpose: styling for SQL table layout and select-column popup.
- Important symbols/config: `.pf-sql-table__select-column-menu` is flex column with `max-height: 500px`; `.pf-sql-table__column-filter` adds popup input margins; `.pf-sql-table` and child toolbar/table classes provide full-height column layout.
- Dependencies/integration: class names match `SelectColumnMenu` and table wrapper usage in the SQL table UI.
- Risks/study notes: hardcoded popup max height and toolbar padding may constrain large menus; nested `.pf-tabs .pf-button` padding overrides indicate tight coupling to tab/button internals.
