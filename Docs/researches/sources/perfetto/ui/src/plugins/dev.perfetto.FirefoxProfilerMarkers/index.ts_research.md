# Research: sources/perfetto/ui/src/plugins/dev.perfetto.FirefoxProfilerMarkers/index.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.FirefoxProfilerMarkers/index.ts`
- Purpose: lays out imported Firefox profiler marker tracks under thread groups, optionally nested by marker category.
- Important symbols:
  `collectMarkerRows()`, `getOrCreateCategoryGroup()`;
  plugin dependency on `ProcessThreadGroupsPlugin`;
  track type filter `firefox_marker`.
- Dependencies: `SliceTrack.create`, `SourceDataset`, `ThreadSliceDetailsPanel`, workspace groups, query arg extraction from `track.dimension_arg_set_id`.
- Integration role: converts low-level imported Gecko marker tracks into a Firefox-Profiler-like thread/category hierarchy in the workspace.
- Risks:
  grouping relies on extracted dimension args being present and typed as expected.
  module-local `categoryGroups` cache keys by `utid:category`; reused only during one trace load.
- Study notes: category wrapper is skipped for threads with only one category to reduce UI noise; each logical marker track becomes a filtered `slice` dataset by `track_id`.
