# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/types.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/types.ts`
- Purpose: shared grouping types for trace-processor track plugins.
- Important symbols: `TopLevelTrackGroup`, `TrackGroupSchema`.
- Integration role: aligns schema files (`counter_tracks.ts`, `slice_tracks.ts`) with plugin grouping logic.
- Study note: `TopLevelTrackGroup` explicitly includes `'PROCESS'` and `'THREAD'` in addition to `StandardGroup`.
