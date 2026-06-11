# Research: sources/perfetto/ui/src/widgets/multiselect.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/multiselect.ts`
- Purpose: controlled Mithril multi-select list with search, bulk select/clear actions, and optional popup wrapper via `PopupMultiSelect`.
- Key symbols: `MultiSelectOption`/`MultiSelectDiff` define the external data contract; `MultiSelectAttrs` controls behaviors like `repeatCheckedItemsAtTop`, `showSelectAllButton`, `fixedSize`; `PopupMultiSelectAttrs` adds button/popup concerns.
- Dependencies/integration: composes `TextInput`, `Checkbox`, `Button`, `EmptyState`, `Popup`, and semantic `Icons`; `onChange` emits diffs only, so parent state owns truth.
- Risks/study notes: `searchText` is internal component state, so search is not externally controllable/persisted; `validateOptions()` throws on duplicate IDs at render time; filtering/search uses `name` only even if a richer `label` is rendered, so display/search can diverge.
