# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/tabs/data_losses.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/tabs/data_losses.ts`
- Purpose: filtered view of `stats` entries with `severity = 'data_loss'`.
- Important symbols: `loadDataLossesData`, `DataLossesTab`; uses shared helpers `loadStatsWithFilter`, `groupByCategory`, `renderErrorCategoryCard`, `renderCategorySection`.
- Dependencies: shared `utils.ts`, `Section`, `GridLayout`.
- Integration role: optional tab and overview drilldown for trace data-loss diagnostics.
- Study note: multi-trace and multi-machine flags are computed from the filtered loss rows only.
