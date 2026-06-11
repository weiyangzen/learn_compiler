# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/operations/operation_component.scss

Source group: `group-007597-7acd75cba211`
Grouped report: `Docs/researches/groups/group-007597-7acd75cba211_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/operations/operation_component.scss`
- Purpose: shared layout styling for query-builder operation editors.
- Important symbols/configuration: imports `common`, `filter.scss`, `aggregations.scss`; styles `.pf-exp-query-operations`, `.pf-exp-editor`, `.pf-select`, `.pf-text-input`, `.pf-exp-delete-button`.
- Dependencies: upstream SCSS partials and CSS variables such as `--pf-color-text-muted` / `--pf-color-danger`.
- Integration role: provides consistent flex layout, spacing, and delete-button hover treatment across operation editor widgets.
- Risks: very small file, but it assumes imported partials define compatible class names and variables.
- Study notes: editors are horizontally arranged with flexible inputs and a danger-colored delete affordance on hover.
