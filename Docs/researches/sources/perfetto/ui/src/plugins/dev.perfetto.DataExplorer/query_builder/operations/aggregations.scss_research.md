# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/operations/aggregations.scss

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/operations/aggregations.scss`
- Purpose: styling for aggregation editor/list UI.
- Important selectors: `.pf-exp-multi-select-container`, `.pf-exp-aggregations-list`, `.pf-exp-aggregation-viewer`, `.pf-exp-aggregation-editor`.
- Dependencies: shared `../common` SCSS, including `$border-radius-large` and `.pf-exp-editor`.
- Integration role: presentation layer for aggregation operations/configuration elsewhere in the query builder.
- Risks: none visible beyond typical fixed-spacing concerns; logic is entirely in the consuming TS code, which is not shown here.
- Study notes: viewer uses monospace and hover styling, implying aggregation expressions are shown as code-like snippets.
