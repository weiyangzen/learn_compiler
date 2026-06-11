# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/operations/filter.scss

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/operations/filter.scss`
- Purpose: comprehensive styling for filter chips, grouped AND/OR layouts, filter summaries, SQL-expression editor container, and filter-node control layout.
- Important selectors: `.pf-filter-chip-wrapper`, `.pf-filter-operator-badge`, `.pf-filter-group`, `.pf-or-group-container`, `.pf-filter-summary`, `.pf-filter-input-options`, `.pf-filters-list`, `.pf-filter-sql-editor`.
- Dependencies: shared `../common` SCSS, app theme vars, and helper functions like `color-mix`.
- Integration role: supports both compact node-details summaries and richer filter-editing UI with grouped logic and enabled/disabled states.
- Risks: many specialized variants increase coupling to exact DOM class structure; large max-width constraints (`250px`, `280px`) may affect long values or narrow layouts.
- Study notes: the styles distinguish grouped logical structure visually (`AND` connectors, `OR` box treatment), which matches the filter logic helpers imported by `VisualisationNode`.
