# Research: sources/perfetto/ui/src/components/widgets/charts/chart_option_builder.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/chart_option_builder.ts`
- Purpose: shared utilities for building consistent ECharts option fragments and measuring axis labels.
- Important symbols/config: `buildAxisOption`, `buildGridOption`, `buildTooltipOption`, `buildBrushOption`, `buildLegendOption`, `buildSelectionMarkArea`, `buildChartOption`; constants include `AXIS_LABEL_FONT_SIZE` and `SELECTION_COLOR`.
- Dependencies: `assertUnreachable`, `LegendPosition`, `EChartsCoreOption`.
- Integration role: centralizes non-theme chart option policy so chart components stay small and consistent.
- Risks: `collectYAxisLabels()` heuristically extracts values from series shapes; unusual series data formats will be ignored, affecting auto-spacing in `EChartView`. `generateNiceTicks()` is approximate and only for width estimation, not authoritative scale logic.
- Study notes: theme colors are deliberately excluded here and injected later by `EChartView`/theme resolution.
