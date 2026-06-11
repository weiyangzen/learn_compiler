# Research: sources/perfetto/ui/src/components/widgets/charts/chart_option_builder_unittest.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/chart_option_builder_unittest.ts`
- Purpose: tests formatting helpers and Y-axis label extraction heuristics.
- Important symbols/config: covers `formatLabel`, `generateNiceTicks`, and `collectYAxisLabels` across numeric, category, pair-array, boxplot-array, and `{value}` object series data.
- Dependencies: helper functions from `chart_option_builder.ts`.
- Integration role: protects the auto-layout support code used by `EChartView.autoAdjustGridSpacing()`.
- Risks: tests validate broad properties rather than exact tick lists in most cases, so subtle layout regressions may still pass.
- Study notes: explicit boxplot coverage shows the intent to scan all numbers in array-valued data, not just first elements.
