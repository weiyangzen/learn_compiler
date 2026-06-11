# Research: sources/perfetto/ui/src/components/aggregation_adapter.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/components/aggregation_adapter.ts`
Adapts legacy aggregation producers into area-selection tabs backed by `SQLDataSource` and `AggregationPanel`. Key pieces are `Aggregator`/`Aggregation` contracts, `selectTracksAndGetDataset()`, `createIITable()`, and `createAggregationTab()` with `AsyncLimiter`, `SerialTaskQueue`, and controlled DataGrid state. Risks are async state races around selection changes, manual disposal of stale data sources, and reliance on dataset schema compatibility.
