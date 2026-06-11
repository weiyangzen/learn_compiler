# Research: sources/perfetto/src/trace_processor/importers/proto/android_camera_event_module.cc

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/android_camera_event_module.cc`
- Purpose: proto importer module for `AndroidCameraFrameEvent`; sorts by request-start timestamp and emits scoped camera-frame slices.
- Key symbols: registers `TracePacket::kAndroidCameraFrameEventFieldNumber`; tokenizer pushes packet keyed by `request_processing_started_ns`; parser builds camera-specific compressed tracks and inserts slices named `Frame N`.
- Dependencies/integration: uses `ProtoImporterModule`, `TrackCompressor`, `SliceTracker`, `TracePacketData`, and Android camera proto.
- Risks/study notes: duration is computed as `responses_all_sent_ns - request_processing_started_ns` with no visible validation for negative/overflow cases.
