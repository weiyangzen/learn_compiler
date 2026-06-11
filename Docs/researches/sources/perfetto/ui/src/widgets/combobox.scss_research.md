# Research: sources/perfetto/ui/src/widgets/combobox.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/combobox.scss`
- Purpose: popup/menu styling for the combobox suggestion list and keyboard-help footer.
- Key symbols/config: `.pf-combobox__popup`, `.pf-combobox__menu`, `.pf-combobox__item.pf-highlight`, and `.pf-combobox__footer` with `<kbd>` styling.
- Dependencies/integration: class names align with `Combobox` and `SuggestionItem`.
- Risks/study: highlighted row uses `--pf-on-color-primary`, which must exist in theme scope; popup content padding is explicitly stripped.
