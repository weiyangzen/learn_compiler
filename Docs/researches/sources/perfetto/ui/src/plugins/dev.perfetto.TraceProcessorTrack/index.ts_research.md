# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/index.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/index.ts`
- Purpose: major plugin that discovers generic trace-processor counter/slice tracks, groups them into workspace hierarchies, and adds area-selection/search/minimap integrations.
- Important symbols: plugin dependencies `ProcessThreadGroupsPlugin`, `StandardGroupsPlugin`; `addCounters`, `addSlices`, `addAggregations`, `createSliceFlameGraphPanel`, `computeSliceFlamegraph`, `addMinimapContentProvider`, `addSearchProviders`.
- Dependencies: many UI/data helpers including `SliceTrack`/`CounterTrack` wrappers, aggregation adapter, flamegraph tooling, SQL temp-table/index helpers, schema tables from `counter_tracks.ts` and `slice_tracks.ts`.
- Integration role: core bridge from generic trace-processor tables (`counter`, `slice`, summary helper modules) into first-class UI tracks and selection tools.
- Risks: extensive dynamic SQL/temp table creation; correctness depends on imported Perfetto modules and stable table schemas. `getGroupByName` derives IDs from `name.toLowerCase().replace(' ', '_')`, replacing only the first space and using `uri: \`/${group}\`` where object groups stringify as `[object Object]`. Search providers and minimap queries can be expensive on large traces.
