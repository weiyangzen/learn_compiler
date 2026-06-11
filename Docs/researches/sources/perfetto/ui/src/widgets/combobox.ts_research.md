# Research: sources/perfetto/ui/src/widgets/combobox.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/combobox.ts`
- Purpose: text input with filterable popup suggestions, keyboard navigation, and free-form fallback item.
- Key symbols: `ComboboxSuggestion`, `Combobox`, internal `isOpen`/`highlightIdx`, `SuggestionItem`, `buildOptionsList()`, fuzzy matching via `FuzzyFinder`, and exact-match fallback `"Use 'value'"`.
- Dependencies/integration: uses `Popup`, `TextInput`, `Menu/MenuItem/MenuDivider`, `HotkeyGlyphs/Keycap`, `classNames`, and `combobox.scss`.
- Risks/study: blur closes the popup immediately, so click/focus timing with popup items is important; fuzzy filtering is skipped while closed for performance; filtered and full lists intentionally duplicate matching items per the documented spec.
