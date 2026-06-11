# Research: sources/perfetto/ui/src/components/distribution_panel.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/distribution_panel.ts`
- Purpose: reusable distribution UI for “instances + histogram + summary stats” over a `Dataset`, with optional equality filtering and brush-linked filtering.
- Important symbols: `DistributionSummary`, `DistributionPanel`, `openDistributionTab()`, `helpIcon()`, `renderDistributionPlaceholder()`, `titleWithHelp()`, `computeNiceBuckets()`, `fetchBounds()`, `fetchStats()`.
- Dependencies/integration: materializes dataset queries with `createPerfettoTable()`, uses `QuerySlot`, `SQLHistogramLoader`, `DataGrid`/`SQLDataSource`, `HistogramSvg`, and `trace.selection.selectSqlEvent()` for instance navigation.
- Risks/study notes: `buildSourceQuery()` inlines equality filters as SQL literals; `toNumericId()` converts bigint ids to JS numbers; `requiredSchema()` trusts `dataset.schema[col]` to exist. The main optimization is sharing one materialized table between the histogram summary and the instances grid.
