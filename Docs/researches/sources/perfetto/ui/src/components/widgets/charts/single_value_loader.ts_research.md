# Research: sources/perfetto/ui/src/components/widgets/charts/single_value_loader.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/single_value_loader.ts`
Purpose: SQL loader for a single aggregated numeric result used by scorecard/gauge-style widgets. Important symbols: `SingleValueData`, `SingleValueLoaderConfig`, `SQLSingleValueLoader`, `buildQueryConfig`, `parseResult`; query config is always `type: 'aggregated'` with one measure and no dimensions. Dependencies/integration: extends `SQLChartLoader`, depends on `ChartSource`, `DEFAULT_MEASURE_ALIAS`, and `ChartAggregation`; returns `{value: 0}` for empty result sets. Risks/study notes: empty/NULL aggregate fallback to zero may hide “no data” versus actual zero unless callers track pending/error separately.
