# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_timeline_v4_model.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_timeline_v4_model.ts`
- Purpose: creates the v4 frame-based timeline table from `chrome_scroll_jank_v4_results` and descendant slices.
- Important symbols: `ScrollFrameClassification`, `SCROLL_TIMELINE_V4_TABLE_DEFINITION`, `createScrollTimelineV4Model()`, CTEs `descendant_slices`, `max_depth`, `frame_layout`, `timeline_slices_without_id`, `timeline_slices_with_id`.
- Dependencies/integration: relies on stdlib `chrome.scroll_jank_v4`, layout helper SQL, and downstream v4 track/details components.
- Risks/study notes: depth calculation multiplies frame layout depth by `(max_depth + 1)` to reserve room for descendants under each frame. IDs are plugin-generated and intentionally unstable across recreations.
