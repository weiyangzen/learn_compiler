# Research: sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/results_table.scss

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/results_table.scss`
- Purpose: minimal styling for reusable query results output, mainly fill-height behavior and error presentation.
- Important selectors: `.pf-results-table--fill-height`, `__error`, `__error-icon`.
- Dependencies/integration: tied to `ResultsTable` DOM structure in `results_table.ts`.
- Risks/study notes: intentionally small; most table rendering behavior is delegated to `DataGrid`.
