# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Frames/actual_frames_track.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Frames/actual_frames_track.ts`
- Purpose: builds the “actual frames” slice track with jank-based colorization.
- Important symbols:
  many precomputed `ColorScheme`s;
  `createActualFramesTrack(...)`;
  internal `getColorSchemeForJank(jankTag, jankSeverityType)`.
- Dependencies: `SliceTrack`, `SourceDataset` rooted at `actual_frame_timeline_slice`, `ThreadSliceDetailsPanel`.
- Integration role: renderer factory used by the Frames plugin for both standard and experimental jank classification tracks.
- Risks:
  unrecognized jank tags map to pink fallback, which may hide taxonomy drift.
  classification choice is controlled by `useExperimentalJankForClassification`, switching between `jank_tag` and `jank_tag_experimental`.
- Study notes: partial-jank and full-jank paths use different palettes; `Non-perceivable Jank` is always near-white.
