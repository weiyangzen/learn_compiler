# Research: sources/perfetto/protos/perfetto/trace/android/frame_timeline_event.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/frame_timeline_event.proto`
Purpose: SurfaceFlinger/App frame timeline and jank analysis events. Key symbols: large `FrameTimelineEvent` `oneof` with expected/actual surface/display starts and `FrameEnd`; enums for `JankType` bitmask, severity, present type, prediction type, and fence state. Dependencies: self-contained. Integration role: reconstructs timeline slices and cross-links app frames to display frames via tokens/cookies. Risks/study: `jank_type` is an int bitmask, not repeated enum; cookies are critical correlation keys and experimental fields are explicitly non-authoritative.
