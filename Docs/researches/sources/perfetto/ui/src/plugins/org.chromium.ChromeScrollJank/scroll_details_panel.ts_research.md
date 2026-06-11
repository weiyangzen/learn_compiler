# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_details_panel.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_details_panel.ts`
- Purpose: details panel for top-level Chrome scroll intervals, combining metadata, metrics, jank lists, and scroll-offset visualization.
- Important symbols: `Data`, `Metrics`, `JankSliceDetails`, `loadMetrics()` chain, `renderMetricsDictionary()`, `getDelayTable()`, and embedded `scrollDeltas` graph vnode.
- Dependencies/integration: queries `chrome_scrolls`, `chrome_scroll_stats`, `chrome_janky_frame_presentation_intervals`, and uses the graph helpers from `scroll_delta_graph.ts`.
- Risks/study notes: stores a Mithril vnode (`scrollDeltas`) as state, which the file itself flags as undesirable. Good study entry for how the plugin summarizes a scroll session end-to-end.
