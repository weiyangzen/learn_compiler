# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/multiselect_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/multiselect_demo.ts`
- Purpose: demonstrates three multi-select surfaces: `MultiSelect`, `PopupMultiSelect`, and `MultiselectInput`.
- Important symbols/config: module-level `availableOptions`, mutable module-level `selectedOptions`, `MultiSelectDiff`, `repeatCheckedItemsAtTop`, `showNumSelected`, popup `position: PopupPosition.Top`.
- Dependencies/integration: uses multiselect widgets, popup positioning, semantic icons, and docs/showcase helpers.
- Risks/study notes: state is shared across all three demos by the module-level `selectedOptions`. In `MultiselectInput`, `onOptionAdd` calls `selectedOptions.filter(...)` without assigning the result, so duplicate-prevention intent is visible but ineffective.
