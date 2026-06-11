# Research: sources/perfetto/ui/src/components/widgets/charts/gauge.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/gauge.ts`
- Purpose: single-value gauge widget built on ECharts gauge series.
- Important symbols/config: `GaugeAttrs` includes bounds, diameter, formatting, height/fill. `applyGaugeTheme()` patches gauge-specific color fields that ECharts theme objects do not cover.
- Dependencies: `EChartView`, `SingleValueData` loader type, chart theme colors.
- Integration role: specialized presentation component for aggregated KPIs.
- Risks: placeholder colors are hardcoded and rely on `resolveOption` patching to theme-aware values. Empty state is `data === undefined && !isPending`; a numeric zero value is displayed normally.
- Study notes: `detail.formatter` closes over preformatted text rather than formatting the callback input, so value display is tied to current render data.
