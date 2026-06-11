# Research: sources/perfetto/ui/src/components/related_events/utils.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/related_events/utils.ts`
- Purpose: helper utilities for relation overlays and pinned-track management.
- Important symbols: `getTrackUriForTrackId()`, `enrichDepths()`, `TrackPinningManager`, internal `RELATION_SCHEMA`.
- Dependencies/integration: uses `UnionDatasetWithLineage` to query multiple track datasets at once, trace track registries/workspace APIs for uri lookup and pinning.
- Risks/study notes: `enrichDepths()` mutates caller-provided target objects in place and swallows failures with `console.error`; it assumes unioned datasets expose `id` and `depth`. `TrackPinningManager` carefully only unpins tracks it pinned itself.
