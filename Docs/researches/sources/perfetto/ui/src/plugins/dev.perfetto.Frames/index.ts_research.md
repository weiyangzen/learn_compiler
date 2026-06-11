# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Frames/index.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Frames/index.ts`
- Purpose: main Frames plugin that discovers expected/actual Android frame timeline tracks, registers them, and adds area aggregation.
- Important symbols:
  plugin id `dev.perfetto.Frames`;
  setting `showExperimentalJankClassification`;
  helpers `addExpectedFrames`, `addActualFrames`, `makeUri`.
- Dependencies: `ProcessThreadGroupsPlugin`, zod-backed settings registration, `createExpectedFramesTrack`, `createActualFramesTrack`, `FrameSelectionAggregator`.
- Integration role: process-scoped track discovery and workspace placement for frame-timeline data.
- Risks:
  experimental track is reload-gated via setting and is intentionally not tagged with `ACTUAL_FRAMES_SLICE_TRACK_KIND`, so it will not feed the frames aggregation.
  `trackIds` are derived from comma-separated SQL `group_concat`; correctness depends on stable formatting.
- Study notes: both queries compute `maxDepth` with `__max_layout_depth`; actual-frame standard track gets both `SLICE_TRACK_KIND` and custom aggregation kind tags.
