# Research: sources/perfetto/ui/src/components/widgets/charts/charts.scss

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/charts.scss`
- Purpose: stylesheet for generic chart containers, popup tooltips, and `EChartView` loading/empty/canvas states.
- Important symbols/config: `.pf-chart`, `.pf-chart-popup`, `.pf-echart-view`, modifier `--fill-parent`, hidden canvas modifier, loading/empty typography.
- Dependencies: CSS variables such as `--pf-color-text-muted`.
- Integration role: base styling imported by `common.ts` so chart widgets share layout and state presentation.
- Risks: ECharts canvas is hidden via `display: none` during loading/empty; `EChartView` compensates with resize/init logic, but incorrect lifecycle ordering could still yield size issues.
- Study notes: popup text classes explicitly use `cursor: text`, implying selectable tooltip content.
