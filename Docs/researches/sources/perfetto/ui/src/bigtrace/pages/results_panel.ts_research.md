# Research: sources/perfetto/ui/src/bigtrace/pages/results_panel.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/pages/results_panel.ts`
Chooses which results-body state to show: empty, running, reopen-needed, unavailable, grid, or error/table/chart tabs. Key symbols are `RunningQuerySpinner`, `renderResultsPanel()`, `renderErrorTab()`, and `renderResultsTabs()`; it derives status from `tab.execution`, `tab.materialize`, `tab.queryResult`, and `TERMINAL_STATUSES`. Risks are many UI-state condition branches and `resultsTabKey` mutation during render.
