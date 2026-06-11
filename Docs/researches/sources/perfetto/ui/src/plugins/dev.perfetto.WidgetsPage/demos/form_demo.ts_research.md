# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/form_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/form_demo.ts`
- Purpose: demonstrates `Form` composition, validation-friendly native inputs, sections, grid layout, and form-in-popup usage.
- Important symbols/config: `renderFormContent(id, options)`, `Form`, `FormLabel`, `FormSection`, `FormGrid`, submit/cancel/reset labels, `required`, `type: 'email'`, `pattern`, and `onSubmit: () => window.alert(...)`.
- Dependencies/integration: uses many widget primitives (`TextInput`, `Select`, `Checkbox`, `Switch`, `Popup`, `Button`).
- Risks/study notes: IDs are namespaced via the `id` prefix parameter to avoid collisions between inline and popup demos. Validation is left to HTML input semantics; alert-based submit handling is demo-only.
