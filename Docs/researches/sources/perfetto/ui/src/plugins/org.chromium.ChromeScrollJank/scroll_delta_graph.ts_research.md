# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_delta_graph.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_delta_graph.ts`
- Purpose: fetches scroll-offset/jank datasets and builds an ECharts scatter plot with jank intervals highlighted.
- Important symbols: query helpers `getInputScrollDeltas`, `getPresentedScrollDeltas`, `getPredictorJankDeltas`, `getJankIntervals`; rendering helpers `buildScrollOffsetsGraph`, `buildScrollGraphOption`, `buildOffsetData`.
- Dependencies/integration: uses Chrome scroll-jank stdlib modules, `EChartView`, chart option builder, and is embedded by `ScrollDetailsPanel`.
- Risks/study notes: timestamps are scaled by `/ 10e8` for chart axes, so callers must understand unit conversion. Filtering predictor deltas from presented deltas is O(n*m); acceptable for small datasets, but not optimized.
