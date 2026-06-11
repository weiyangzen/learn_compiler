# Research: sources/perfetto/src/trace_processor/importers/ftrace/v4l2_tracker.cc

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/v4l2_tracker.cc`
- Purpose: parses V4L2 and vb2 buffer lifecycle tracepoints into per-thread instant slices and links queue/dequeue pairs with flows.
- Important symbols: `ParseV4l2Event` decodes six tracepoint variants into a shared `BufferEvent`; `AddSlice` creates a zero-duration slice on the thread track; `queued_buffers_` maps a Murmur hash of `{minor, sequence, type, index}` to the `QBUF` slice so `DQBUF` can attach a flow. Helper structs map enum values (`type`, `field`, `timecode_type`) and stringify flag bitmasks.
- Dependencies/integration: uses `ProcessTracker`, `SliceTracker`, `FlowTracker`, `TrackTracker`, `TraceStorage`, and pbzero V4L2 schemas.
- Risks/study notes: only `V4l2Qbuf/Dqbuf` participate in flow pairing; vb2 variants just emit slices. Stringification of flags is recomputed per event and unknown enum values return `kNullStringId`, so consumers must tolerate missing textual decoding.
