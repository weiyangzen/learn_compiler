# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Frames/expected_frames_track.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Frames/expected_frames_track.ts`
- Purpose: builds the “expected frames” slice track with a single green color scheme.
- Important symbols: `createExpectedFramesTrack(...)`, constant `GREEN`.
- Dependencies: `SliceTrack`, `SourceDataset` from `expected_frame_timeline_slice`, `ThreadSliceDetailsPanel`.
- Integration role: paired with actual-frames tracks to visualize expected frame timelines per process.
- Risks: minimal logic; correctness mostly depends on upstream track grouping and schema alignment.
- Study notes: unlike actual frames, no custom classification or extra columns beyond standard slice basics.
