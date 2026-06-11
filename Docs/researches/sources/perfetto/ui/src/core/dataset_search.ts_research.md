# Research: sources/perfetto/ui/src/core/dataset_search.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/dataset_search.ts`
- Purpose: searches track-backed datasets through provider-defined filter expressions and returns timestamp-sorted track-event hits.
- Important symbols: `SearchResult`, `searchTrackEvents`, `searchTracksUsingProvider`, `UnionDatasetWithLineage`, and local `indent()` SQL helper.
- Dependencies/integration: expects `SearchProvider.selectTracks()` and `getSearchFilter()`, `Track.renderer.getDataset()`, dataset schema checks via `implements`, lineage columns `__groupid`/`__partition`, and engine query iteration with `NUM/LONG/NUM_NULL`.
- Risks/study notes: result dedup key is `${id}-${track.uri}`, so same event ID on different track URIs remains distinct; when `filter.join` is present it is appended verbatim into SQL; lineage resolution currently does a linear `find()` back to `trackDatasetPairs` per resolved source dataset.
