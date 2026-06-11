# Research: sources/perfetto/ui/src/core/search_manager.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/search_manager.ts`
- Purpose: search orchestration, async debouncing/serialization, result navigation, and provider registration.
- Important symbols/config: feature flag `datasetSearch`; `search`, `stepForward`, `stepBackwards`, `executeDatasetSearch`; state fields `_searchGeneration`, `_results`, `_resultIndex`, `_searchInProgress`.
- Dependencies/integration: depends on `Engine`, `TrackManagerImpl`, `TimelineImpl`, `Workspace`, `AsyncLimiter`, `executeSqlSearch`, `searchTrackEvents`, and provider extensions.
- Risks/study notes: stale searches are dropped via generation checks. `AsyncLimiter` serializes work but does not cancel underlying queries. Dataset search assumes all provider-backed results are source `'event'` and fills unknown `utid` with `-1`.
