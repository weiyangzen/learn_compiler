# Research: sources/perfetto/ui/src/bigtrace/pages/status_box.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/pages/status_box.ts`
Renders the async-query status strip for persistent queries. Important exports are `formatDurationS()` and `renderStatusBox()`, which read `queryStore` state, display trace/row compact counts with inline progress bars, and use `refreshAsyncStatus()` to manually sync backend status plus `BigtraceAsyncDataSource.refresh()`. Risks: direct console logging on refresh failure, progress bars assume total counts are meaningful, and refresh mutates `lastProcessedRows`/store out of band.
