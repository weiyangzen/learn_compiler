# Research: sources/perfetto/ui/src/bigtrace/pages/results_grid.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/pages/results_grid.ts`
Builds the results table area around `DataGrid` for both in-memory and async result sources. `renderResultsGrid()` handles async schema loading/error states, while `renderDataGrid()` derives `ColumnSchema`, link rendering for a `link` column, visible-column filtering based on `TRACE_METADATA` settings, toolbar summary, and copy-query action. Risks: column inference is weakly typed, export returns only loaded rows for async sources, and schema loading relies on `BigtraceAsyncDataSource` side effects.
