# Research: sources/perfetto/ui/src/plugins/com.android.CujFrameDebugTrack/index.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.CujFrameDebugTrack/index.ts`
- Purpose: debug helper that pins jank CUJs and adds a synthetic debug slice track showing frame boundaries relevant to blocking-call analysis.
- Key symbols: command `com.android.CujFrameDebugTrack`, `frameBoundariesConfig()`.
- Dependencies: `AndroidCujsPlugin`, stdlib module `android.frame_blocking_calls.blocking_calls_aggregation`, `addDebugSliceTrack`.
- Integration role: bridges CUJ pinning with the `_extended_frame_boundary` table exported by the blocking-calls aggregation module.
- Risks/study notes: assumes `_extended_frame_boundary` exists after module include; command callback does not await `addDebugSliceTrack`; resulting track is purely debug-oriented and not auto-created.
