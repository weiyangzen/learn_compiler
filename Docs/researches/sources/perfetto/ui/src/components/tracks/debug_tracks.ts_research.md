# Research: sources/perfetto/ui/src/components/tracks/debug_tracks.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/tracks/debug_tracks.ts`
- Purpose: creates temporary user-facing debug slice/counter tracks from arbitrary SQL, optionally pivoted by a selected column.
- Important symbols: `addDebugSliceTrack()`, `addDebugCounterTrack()`, `createTableForSliceTrack()`, `createTableForCounterTrack()`, `addPivotedSliceTracks()`, `addPivotedCounterTracks()`, `RAW_PREFIX`.
- Dependencies/integration: materializes SQL with `createPerfettoTable()`, registers `SliceTrack`/`CounterTrack`, pins `TrackNode`s into the current workspace, and uses `DebugSliceTrackDetailsPanel` plus `getColorForSlice()`.
- Risks/study notes: `trackCounter` is a process-global incrementer, not trace-scoped; auto-discovering `rawColumns` issues a `LIMIT 0` query over the source SQL; pivot mode creates one track per distinct pivot value and filters via SQL literal equality.
