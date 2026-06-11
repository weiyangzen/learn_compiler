# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/frame_timeline_model.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/frame_timeline_model.ts`
- Purpose: constructs a synthetic frame-timeline table from `Extend_VSync` slices and their Android choreographer arguments.
- Important symbols: `FrameTimelineSliceClassification` enum, `createFrameTimelineModel()`, `CreateFrameTimelineModelArgs`, `FrameTimelineModel`, large SQL with `extend_vsync_slices`, `frame_timelines`, descendant/header layout, and final `hasFrameTimelines` probe.
- Dependencies/integration: relies on `generateSqlWithInternalLayout`, `tryQuery`, extracted slice args, and downstream `frame_timeline_track`.
- Risks/study notes: heavy SQL transformation with multiple fallback paths, including traces that only record the preferred timeline. Good example of converting nested arg data into a hierarchical track model.
