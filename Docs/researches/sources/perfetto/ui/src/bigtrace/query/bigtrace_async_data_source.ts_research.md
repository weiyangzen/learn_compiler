# Research: sources/perfetto/ui/src/bigtrace/query/bigtrace_async_data_source.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/query/bigtrace_async_data_source.ts`
`DataSource` adapter that pages BigTrace materialized results into the generic `DataGrid`. Important pieces are sort/filter alias remapping, stable filter key generation via `encodeFilters()`, `fetchMoreRows()`, `refresh()`, and `ensureResultsLoaded()`; it preserves wire strings to avoid 64-bit coercion. Integration is with `BigtraceQueryClient` and `DataGrid` model semantics; risks are export-only-loaded-window behavior, concurrent fetch suppression possibly skipping transient requested ranges, and mutable cached columns/error state.
