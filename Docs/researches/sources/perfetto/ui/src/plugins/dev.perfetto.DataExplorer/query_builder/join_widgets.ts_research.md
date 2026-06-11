# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/join_widgets.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/join_widgets.ts`
- Purpose: reusable Mithril components for join-source selection, join-condition display, and join-column inclusion/aliasing.
- Important symbols: `JoinSourceCard`, `JoinConditionSelector`, `JoinConditionDisplay`, `JoinColumnSelector` and their attrs interfaces.
- Dependencies: `ColumnInfo`, shared widgets (`OutlinedField`, `ResultsPanelEmptyState`, `ColumnSelector`, `Card`, `Checkbox`, `TextInput`), `classNames`.
- Integration role: presentation layer for join-capable nodes and related modals.
- Risks: duplicate/conflict detection is UI-only here; actual validation must exist elsewhere. `JoinConditionSelector` computes `hasValidJoin` but only uses it for CSS class, not functional enablement.
- Study notes: `JoinSourceCard` disables selecting a duplicate output column unless that column is already checked, allowing alias edits to resolve conflicts.
