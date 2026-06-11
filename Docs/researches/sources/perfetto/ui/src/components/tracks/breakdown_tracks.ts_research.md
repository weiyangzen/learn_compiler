# Research: sources/perfetto/ui/src/components/tracks/breakdown_tracks.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/tracks/breakdown_tracks.ts`
- Purpose: programmatically builds a hierarchy of aggregation counter tracks and optional child slice/pivot tracks from SQL dimensions.
- Important symbols: `BreakdownTrackAggType`, `BreakdownTracks`, `BreakdownTrackSqlInfo`, `createTracks()`, `createBreakdownHierarchy()`, `createCounterTrackNode()`, `createSliceTrackNode()`.
- Dependencies/integration: creates `CounterTrack` and `SliceTrack` renderers, registers workspace `TrackNode`s, optionally loads Perfetto modules, and for non-`COUNT` aggregation defines helper SQL function/table state.
- Risks/study notes: dynamic SQL is pervasive; filter clauses are built from stringified values and can produce invalid `column = ` fragments if a filter value is absent; per-dimension hierarchy order is exactly `aggregation.columns`, then `slice.columns`, then `pivot.columns`.
