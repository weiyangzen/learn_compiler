# Research: sources/perfetto/ui/src/widgets/multiselect_input.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/multiselect_input.ts`
- Purpose: autocomplete-style multi-select where selected values render as removable `Chip`s and the popup is tied to input focus.
- Key symbols: `Option {key,label}`; `MultiselectInputAttrs` is fully controlled for selected keys via `selectedOptions`, `onOptionAdd`, `onOptionRemove`; internal state tracks `currentTextValue`, `selectedItemIndex`, `popupIsOpen`.
- Dependencies/integration: uses controlled `Popup` (`isOpen`, `closeOnEscape=false`, `closeOnOutsideClick=false`), `Stack` for chip layout, `Icon`/`Chip`/`EmptyState`; `onmousedown.preventDefault()` inside popup preserves input focus.
- Risks/study notes: selected option lookup is `options.find(...)` per chip render; `selectedItemIndex` is only reset on input change, so option list mutations can stale the highlight; closing depends on blur, so any focus-management changes in children could affect popup lifetime.
