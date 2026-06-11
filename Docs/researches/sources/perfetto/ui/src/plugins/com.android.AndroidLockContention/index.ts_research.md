# Research: sources/perfetto/ui/src/plugins/com.android.AndroidLockContention/index.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidLockContention/index.ts`
- Purpose: main plugin for custom owner tracks, arrow overlays, navigation history, and debugging commands around Android lock contention.
- Key symbols: `AndroidLockContentionPlugin`, `connectionsSlot`, `highlightedTargetIds`, `pinningManager`, `currentBlockedSlice`, `contextualJump()`, `selectAndNavigate()`, `fetchConnections()`, `registerOwnerTrack()`, `LockContentionNavigation`.
- Dependencies: `LOCK_CONTENTION_SQL` bootstraps backing tables; uses `SliceTrack`, `SourceDataset`, `TrackNode`, `RelatedEventsOverlay`, `TrackPinningManager`, `enrichDepths()`, `addDebugSliceTrack()`.
- Integration role: materializes synthetic “blocking contentions by owner thread” tracks, wires `]`/`[` navigation, and bridges between original slices and custom owner views with arrows.
- Risks/study notes: `contextualJump()` appears to query the same owner-events table twice, so the second branch may be redundant or mistaken; connection-building does per-target extra queries (`slice` lookup, depth enrichment); `registerOwnerTrack()` creates workspace nodes but only inserts beside a thread node when a matching base track is found.
