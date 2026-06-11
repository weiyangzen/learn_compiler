# Research: sources/perfetto/src/trace_processor/importers/proto/graphics_frame_event_parser.cc

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/graphics_frame_event_parser.cc`
Parses older `GraphicsFrameEvent` buffer events into both per-event slices and synthesized phase slices for APP, GPU wait, SurfaceFlinger, and Display stages. It keys state by `(buffer_id + layer_name)`, tracks last dequeue/queue/acquire/latch timestamps, updates frame numbers retroactively when queue arrives, and closes/open phase slices based on event ordering. Dependencies are slice/event/track/stats infrastructure and `GraphicsFrameEvent` schema. Risks: parser is order-sensitive, compensates for missing queue events heuristically, uses interned composite string keys, and can emit imperfect durations when traces are incomplete.
