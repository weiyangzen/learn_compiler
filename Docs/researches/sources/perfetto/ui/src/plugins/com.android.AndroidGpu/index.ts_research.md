# Research: sources/perfetto/ui/src/plugins/com.android.AndroidGpu/index.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidGpu/index.ts`
- Purpose: Android-specific post-processing plugin that rewrites certain GPU counter tracks to display rate-delta semantics correctly.
- Key symbols: `isRateDelta()`, `CumulativeSumCounterTrack`, plugin dependencies `[GpuPlugin, TraceProcessorTrackPlugin]`.
- Dependencies/integration: checks Android fingerprint metadata, scans already-registered GPU tracks by tags, re-registers replacement tracks, and retargets workspace nodes to the new URI.
- Risks/study notes: rate-delta detection is explicitly heuristic and described as “extremely hacky”; there is a stray `console.log(gpuCounterTracks)`; track replacement assumes one `trackId` per GPU counter track.
