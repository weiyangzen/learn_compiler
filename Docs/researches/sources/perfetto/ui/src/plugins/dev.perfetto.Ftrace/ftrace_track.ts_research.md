# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/ftrace_track.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/ftrace_track.ts`
- Purpose: creates a per-CPU ftrace timeline track whose dataset reacts to filter-store changes.
- Important symbols: `createFtraceTrack`, `FTRACE_INSTANT_WIDTH_PX`.
- Dependencies: `SliceTrack`, dynamic `SourceDataset`, `materialColorScheme`, `FtraceEventDetailsPanel`.
- Integration role: leaf track renderer used by the Ftrace plugin for each discovered CPU.
- Risks:
  SQL source is rebuilt with interpolated excluded names on every render cycle if filter state changes.
  comment notes dataset function is polled every render, so expensive string rebuilds are on the hot path.
- Study notes: root table is `ftrace_event`; the track uses custom instant rendering width and tooltips by event name.
