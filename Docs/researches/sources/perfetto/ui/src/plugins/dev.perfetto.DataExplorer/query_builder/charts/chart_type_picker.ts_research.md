# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/charts/chart_type_picker.ts

Source group: `group-007591-9b529bd77b07`
Grouped report: `Docs/researches/groups/group-007591-9b529bd77b07_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/charts/chart_type_picker.ts`
- Purpose: renders a chart-type picker grid with SVG previews.
- Important symbols/configuration: `CHART_PREVIEW_RENDERERS`, `renderChartTypePickerGrid`, and `renderChartTypeCard`.
- Dependencies/integration: uses `ChartType`, `CHART_TYPES`, and `ChartTypeDefinition`; styling hooks rely on CSS classes like `.pf-chart-type-picker__card` and theme CSS variables.
- Behavior: each chart type has a schematic inline SVG preview using CSS-variable colors applied through inline styles because SVG presentation attributes do not resolve `var()`.
- Risks: preview set must stay in sync with supported `ChartType` values; missing renderer coverage would be compile-time relevant because of `Record<ChartType, ...>`.
- Study notes: selected-state styling is purely class-based via `pf-selected`.
