# Research: sources/perfetto/ui/src/plugins/org.chromium.LoadLine2/index.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.LoadLine2/index.ts`
- Purpose: plugin that materializes LoadLine 2 metric/breakdown tables and exposes them as slice tracks when relevant traces are detected.
- Important symbols: `METRIC_QUERY`, `generateBreakdownQuery(metric)`, URIs for metric/visual/interactive tracks, `isLoadLineTrace()`, `prepareTables()`, `registerTrack()`, `addTracks()`.
- Dependencies/integration: uses stdlib module `chrome.loadline_2`, `SliceTrack`, `SourceDataset`, and workspace `TrackNode`s.
- Risks/study notes: `onTraceLoad()` calls `prepareTables(trace)` without `await`, then immediately registers tracks and adds nodes; that is a visible race risk. `addTracks()` nests breakdown tracks under the metric track node rather than under a dedicated summary group.
