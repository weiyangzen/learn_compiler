# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TrackEvent/index.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TrackEvent/index.ts`
- Purpose: builds UI tracks from `track_event` summary metadata, including slice tracks, counter tracks, summary-only group tracks, and selection flamegraphs for callstacks.
- Important symbols: plugin dependencies on process/thread grouping, generic TP tracks, thread metadata, and process summaries; temp tables `__track_event_tracks` and `__trackevent_track_layout_depth`; `createTrackEventDetailsPanel`; `createTrackEventCallstackFlamegraphTab`.
- Dependencies: module `viz.summary.track_event`, `createTraceProcessorSliceTrack`, `TraceProcessorCounterTrack`, `GroupSummaryTrack`, `ThreadPlugin`, `ProcessSummaryPlugin`, flamegraph helpers, store state schema.
- Integration role: specialized counterpart to `TraceProcessorTrackPlugin` for higher-level `track_event` data, preserving hierarchy via `parentId` and supporting callstack-aware selections.
- Risks: skips builtin counters entirely (`builtinCounterType !== null`), which is intentional but hides some data. Parent-node resolution assumes `trackIdToTrackNode` already contains `parentId`; malformed ordering would throw. Area-selection callstack flamegraph only includes tracks with `tags.hasCallstacks === true`, so metadata correctness is critical.
