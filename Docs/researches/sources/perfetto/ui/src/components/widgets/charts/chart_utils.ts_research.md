# Research: sources/perfetto/ui/src/components/widgets/charts/chart_utils.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/chart_utils.ts`
- Purpose: small shared chart utilities for formatting, aggregation typing, percentile calculation, SQL identifier validation, and ECharts brush extraction.
- Important symbols/config: `ChartAggregation`, `formatNumber`, `isIntegerAggregation`, `percentile`, `validateColumnName`, `extractBrushRange`, `extractBrushRect`.
- Dependencies: datagrid `AggregateFunction`; re-exports `EChartBrushEndParams`.
- Integration role: low-level support used across chart builders/loaders/components.
- Risks: `validateColumnName` permits only simple identifiers, so it intentionally rejects quoted or dotted names. `percentile` sorts a copied array each call; fine for UI-sized data, not large repeated workloads.
- Study notes: brush helpers are intentionally tolerant of loosely typed event payloads.
