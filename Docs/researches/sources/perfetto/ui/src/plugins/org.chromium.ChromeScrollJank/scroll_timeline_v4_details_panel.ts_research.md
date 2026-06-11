# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_timeline_v4_details_panel.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_timeline_v4_details_panel.ts`
- Purpose: details panel for the v4 frame-centric scroll timeline.
- Important symbols: `frameData`, `sliceDetails`, `queryFrameData()`, `querySliceDetails()`, `renderReferences()` with links to original slice, related tracks, and multiple stdlib tables.
- Dependencies/integration: joins plugin model rows with `chrome_scroll_jank_v4_results`, uses raw slice details rendering, and links to EventLatency and scroll timeline tracks.
- Risks/study notes: useful reference for preserving provenance from synthetic model rows back to original trace slices. Parent/child distinction is again controlled by `parentId`.
