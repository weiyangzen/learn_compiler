# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/charts/chart_config_popup.ts

Source group: `group-007591-9b529bd77b07`
Grouped report: `Docs/researches/groups/group-007591-9b529bd77b07_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/charts/chart_config_popup.ts`
- Purpose: renders the per-chart settings form popup for editing `ChartConfig`.
- Important symbols/configuration: `pickMeasureColumn`, `ChartConfigPopupContext`, `ChartConfigPopupOptions`, `renderChartConfigPopup`; supports chart type, primary column, Y column, aggregation, measure column, series/group, size, orientation, and histogram bin count.
- Dependencies/integration: uses `ChartColumnProvider`, chart type registry (`CHART_TYPES`, `getChartTypeDefinition`, `isValidChartType`), `Select`, `Form`, and `FormLabel`.
- Behavior: adapts visible controls to chart capabilities, preserves/repicks `measureColumn` on aggregation changes, and hides chart-type selection when requested.
- Risks: config updates are incremental and permissive; invalid combinations are mostly prevented by UI filtering, not by strong typing here. Bin count parsing silently clears invalid input.
- Study notes: `COUNT_DISTINCT` is treated specially because it can use any column; numeric aggregations require numeric chartable columns.
