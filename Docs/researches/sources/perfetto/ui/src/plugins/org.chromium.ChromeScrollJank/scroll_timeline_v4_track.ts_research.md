# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_timeline_v4_track.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_timeline_v4_track.ts`
- Purpose: renderer for the v4 frame-based model.
- Important symbols: palette constants, `toColorScheme(classification)`, `createScrollTimelineV4Track(trace)`.
- Dependencies/integration: consumes `SCROLL_TIMELINE_V4_TRACK.tableName`, `ScrollFrameClassification`, and `ScrollTimelineV4DetailsPanel`.
- Risks/study notes: descendant slices intentionally fall back to default name-based coloring, while top-level frame classes get stable semantic colors.
