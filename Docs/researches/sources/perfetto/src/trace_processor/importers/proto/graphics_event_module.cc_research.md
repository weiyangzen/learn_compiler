# Research: sources/perfetto/src/trace_processor/importers/proto/graphics_event_module.cc

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/graphics_event_module.cc`
Dispatcher module for graphics-related trace packet fields. It registers frame timeline, GPU counters/render stages/logs/memory, graphics frame events, Vulkan memory/API, and forwards each field to the relevant parser object, passing sequence state where needed. Dependencies are `GpuEventParser`, `GraphicsFrameEventParser`, and `FrameTimelineEventParser`. Risk/study note: field-to-parser routing is centralized here, so new graphics packet support must be added both in registration and the switch.
