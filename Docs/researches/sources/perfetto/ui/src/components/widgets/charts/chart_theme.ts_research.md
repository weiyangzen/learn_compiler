# Research: sources/perfetto/ui/src/components/widgets/charts/chart_theme.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/chart_theme.ts`
- Purpose: reads Perfetto CSS variables into a chart-theme object.
- Important symbols/config: `ChartThemeColors` and `getChartThemeColors(el)`; reads `--pf-chart-color-1..8`, text/border/background/accent colors, and `--pf-font-compact`.
- Dependencies: DOM `getComputedStyle`.
- Integration role: theme bridge consumed by `EChartView` and resolver hooks like gauge/sankey/histogram palette customization.
- Risks: assumes CSS variables are defined on or above the provided element; missing vars yield empty strings except font family fallback to `sans-serif`.
- Study notes: chart color palette size is fixed at 8 in this helper.
