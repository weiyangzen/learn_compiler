# Research: sources/perfetto/ui/src/plugins/com.android.LargeScreensPerf/index.ts

Source group: `group-007586-ca45433a9824`
Grouped report: `Docs/researches/groups/group-007586-ca45433a9824_research.md`

## `sources/perfetto/ui/src/plugins/com.android.LargeScreensPerf/index.ts`
Purpose: helper plugin for organizing fold/unfold related tracks in Android large-screen traces. Important symbols: command `com.android.UnfoldLatencyTracks`, grouping helpers `addFoldedStateTrackToDeviceState`, `pinCoreTracks`, `addUnfoldMiscSection`, `addUnfoldAnimationSection`, `addUnfoldDisplaySwitchingSection`, SQL-based `findPhotonicModulatorTrack`. Dependencies: workspace `TrackNode`, `StandardGroupsPlugin`, `TraceProcessorTrackPlugin`, engine query API. Integration role: mostly rearranges/clones existing tracks into curated workspace sections rather than generating new datasets. Risks/study notes: heavy reliance on track-name conventions and string matching; cloning/pinning behavior is workspace-mutative and can diverge if upstream track naming changes.
