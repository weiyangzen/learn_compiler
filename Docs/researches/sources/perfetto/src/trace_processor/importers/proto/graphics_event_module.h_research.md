# Research: sources/perfetto/src/trace_processor/importers/proto/graphics_event_module.h

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/graphics_event_module.h`
Declares the graphics module and aggregates three parser instances. API is standard `ProtoImporterModule` override surface plus destructor. Integration role is module-level grouping of Android graphics and GPU packet parsing. The embedded parser composition reflects a split between generic GPU events, older graphics frame events, and newer frame timeline events.
