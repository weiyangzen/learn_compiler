# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/trace_processor_slice_track.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/trace_processor_slice_track.ts`
- Purpose: generic factory for slice-track renderers over one or multiple trace-processor track IDs.
- Important symbols: `createTraceProcessorSliceTrack`, shared `schema`, `getDataset`; `fillRatio` from `thread_dur/dur`; colorization from `correlation_id`, `name`, or `id`.
- Dependencies: `SliceTrack`, `ThreadSliceDetailsPanel`, `getColorForSlice`, `SourceDataset`, `createPerfettoTable`.
- Integration role: reused by both generic trace-processor tracks and track-event tracks to render slice rows consistently.
- Risks: multi-track mode depends on `experimental_slice_layout` plus external `depthTableName`; wrong/missing depth table yields bad layout. If `depthTableName` is omitted, helper creates a temp table with a predictable name based on first track ID, so callers must avoid collisions.
