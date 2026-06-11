# Research: sources/perfetto/src/trace_processor/importers/proto/android_camera_event_module.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/android_camera_event_module.h`
- Purpose: declares Android camera proto module interface.
- Key API: `TokenizePacket`, `ParseTracePacketData`, and private `InsertCameraFrameSlice`.
- State: stores `TraceProcessorContext*`.
- Study notes: tokenization and parsing are intentionally separated because packet timestamp source differs from enclosing trace packet timestamp.
