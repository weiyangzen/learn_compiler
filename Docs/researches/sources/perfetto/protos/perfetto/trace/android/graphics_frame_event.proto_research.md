# Research: sources/perfetto/protos/perfetto/trace/android/graphics_frame_event.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/graphics_frame_event.proto`
Purpose: SurfaceFlinger graphics buffer lifecycle events. Key symbols: `GraphicsFrameEvent.BufferEventType`, nested `BufferEvent`, wrapper `GraphicsFrameEvent`. Dependencies: self-contained. Integration role: low-level per-buffer event stream tied to frame numbers/layers. Risks/study: if `duration_ns` is absent the event is instantaneous; event type taxonomy mixes producer, compositor, and fence stages.
