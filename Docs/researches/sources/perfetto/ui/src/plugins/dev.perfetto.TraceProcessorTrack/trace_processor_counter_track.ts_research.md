# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/trace_processor_counter_track.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/trace_processor_counter_track.ts`
- Purpose: specialized `CounterTrack` wrapper that binds a trace-processor `track_id` and supports click selection plus details panels.
- Important symbols: `TraceProcessorCounterTrackAttrs`, `TraceProcessorCounterTrack`, `onMouseClick`, `getSelectionDetails`, `detailsPanel`.
- Dependencies: base `CounterTrack`, `CounterDetailsPanel`, `TrackMouseEvent`, query decoders `LONG/LONG_NULL/NUM`.
- Integration role: renderer used by generic trace-processor counter plugin and reused by track-event counter tracks.
- Risks: `onMouseClick` selects the last sample strictly before clicked time (`ts < time`), so clicking exactly on first sample timestamp can miss it. Class assumes `rootTable` has `id`, `ts`, and `track_id` columns.
