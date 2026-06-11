# Research: sources/perfetto/ui/src/widgets/form.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/form.scss`
- Purpose: styling for forms, labels, sections, grids/rows, and common embedded inputs.
- Key symbols/config: `.pf-form__button-bar|__label|__row|__grid|__section`, invalid styling for `.pf-select` and `.pf-text-input`, and popup-menu spacing override.
- Dependencies/integration: class names are produced by `Form`, `FormLabel`, `FormRow`, `FormGrid`, `FormSection`.
- Risks/study: validation styles assume specific child widget class structures, notably `.pf-text-input:has(input:invalid)`.
