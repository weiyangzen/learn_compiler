# Research: sources/perfetto/protos/perfetto/trace/android/camera_event.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/camera_event.proto`
Purpose: high-detail camera pipeline profiling for frames and session topology. Key symbols: `AndroidCameraFrameEvent`, `CaptureResultStatus`, `CameraNodeProcessingDetails`, `AndroidCameraSessionStats.CameraGraph` with nodes/edges and vendor extension blobs. Dependencies: self-contained. Integration role: records per-frame timings plus slower-changing graph/session metadata. Risks/study: many timestamps are CLOCK_BOOTTIME and semantically distinct; vendor blobs are opaque versioned payloads, so stable consumers should gate on `vendor_data_version`.
