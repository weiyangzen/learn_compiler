# Research: sources/perfetto/ui/src/components/widgets/charts/echart_view.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/echart_view.ts`
- Purpose: central ECharts/Mithril integration layer with theme registration, auto grid spacing, resize handling, loading/empty states, and event binding.
- Important symbols/config: `EChartViewAttrs`, `EChartEventHandler`, `resolveOption`, `activeBrushType`; one-time `ensureEChartsSetup()` registers all supported ECharts chart/component types. `autoAdjustGridSpacing()` measures y-axis labels to set `grid.left` and `nameGap`.
- Dependencies: ECharts core/charts/components/renderers, `getChartThemeColors`, `SimpleResizeObserver`, `Spinner`, DOM canvas text measurement helpers, Mithril redraw.
- Integration role: every ECharts-based chart in this subset goes through this component; it is the theme and lifecycle authority.
- Risks: option-change detection uses `JSON.stringify(resolvedOption)`, which can be expensive and sensitive to non-JSON-safe values or key-order churn. Theme change detection hashes a subset of theme fields. Handler wrapping always calls `m.redraw()`, which may be excessive for high-frequency events. `applyResolveOption()`/theme resolvers mutate or replace options depending on caller behavior.
- Study notes: charts are lazily initialized only when an option exists because hidden canvases initialize at `0x0`. Auto-spacing intentionally skips dual-axis `yAxis` arrays.
