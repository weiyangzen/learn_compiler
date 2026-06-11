# Research: sources/perfetto/ui/src/components/widgets/charts/line_chart.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/line_chart.ts`
- Purpose: general multi-series line chart with optional brushing, selection shading, legend, stacked-area mode, grid lines, markers metadata, and click callbacks.
- Important symbols/config: `LineChartAttrs` is extensive; `buildLineOption()` converts points to `[x,y]`, uses `buildSelectionMarkArea()` on the first series, and switches x-axis to `time` when stacked to satisfy ECharts behavior.
- Dependencies: `EChartView`, option builders, `LegendPosition`, `formatNumber`, brush helpers.
- Integration role: core time/sequence visualization primitive for multiple loaders, including CDF.
- Risks: `markers` attr is declared but not rendered anywhere in this visible file. Stacked mode assumes aligned X domains across series but does not validate. `onSeriesClick` only returns series name, not point context.
- Study notes: legend defaults to visible only when multiple series exist. `scaleAxes` allows non-zero-baseline plots.
