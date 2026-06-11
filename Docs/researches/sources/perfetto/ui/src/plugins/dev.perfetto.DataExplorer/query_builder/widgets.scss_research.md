# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/widgets.scss

Source group: `group-007597-7acd75cba211`
Grouped report: `Docs/researches/groups/group-007597-7acd75cba211_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/widgets.scss`
- Purpose: large shared stylesheet for query-builder widgets, forms, drag/drop lists, inline fields, metrics-export UI, and trace-summary presentation.
- Important symbols/configuration: imports `common` and `node_styling_widgets`; defines many reusable classes including `.pf-exp-list-item`, `.pf-exp-action-buttons`, `.pf-exp-form-list-item`, `.pf-outlined-field`, `.pf-outlined-multiselect`, `.pf-inline-field`, metrics modal/layout classes, and trace-summary detail classes.
- Dependencies: shared CSS variables, imported selectors, widget class names, and browser support for container queries, `color-mix`, and `@extend`.
- Integration role: acts as the main visual vocabulary for the query builder’s custom controls and specialized modal/layout components beyond node-specific styles.
- Risks: broad styling surface means imported selector or variable changes can have wide ripple effects; advanced CSS features (`@container`, `color-mix`) are compatibility dependencies.
- Study notes: the file is organized by widget families, with strong emphasis on responsive form layouts, accessible focus states, and grid/flex scaffolding for metrics-related modals and drag/drop editors.
