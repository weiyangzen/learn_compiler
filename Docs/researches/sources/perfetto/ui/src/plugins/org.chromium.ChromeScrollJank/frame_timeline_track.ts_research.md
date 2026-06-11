# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/frame_timeline_track.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/frame_timeline_track.ts`
- Purpose: renderer for the frame-timeline model table with classification-based coloring.
- Important symbols: fixed `ColorScheme` constants, `toColorScheme(classification)`, `createFrameTimelineTrack(trace, uri, tableName)`.
- Dependencies/integration: uses `SliceTrack`, `SourceDataset`, `FrameTimelineSliceClassification`, and default slice coloring for `EXTEND_VSYNC`.
- Risks/study notes: no custom details panel, so the track is visualization-first. Classification values must stay aligned with the model enum.
