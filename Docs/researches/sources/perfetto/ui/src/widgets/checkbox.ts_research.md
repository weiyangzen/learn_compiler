# Research: sources/perfetto/ui/src/widgets/checkbox.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/checkbox.ts`
- Purpose: checkbox/switch wrapper with optional left/right labels.
- Key symbols: `CheckboxAttrs` adds `label`, `labelLeft`, `variant`; `Checkbox.view()` renders a `<label>` root, hidden `<input type=checkbox>`, then either switch span or SVG tick box.
- Dependencies/integration: imports `classNames`, `HTMLCheckboxAttrs`, and `checkbox.scss`.
- Risks/study: most forwarded `HTMLCheckboxAttrs` are spread onto the outer `<label>`, while the real `<input>` only gets `disabled` and `checked`; handlers/`name`/`value` attrs therefore do not reach the input unless added elsewhere.
