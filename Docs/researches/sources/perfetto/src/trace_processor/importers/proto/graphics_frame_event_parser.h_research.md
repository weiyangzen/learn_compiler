# Research: sources/perfetto/src/trace_processor/importers/proto/graphics_frame_event_parser.h

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/graphics_frame_event_parser.h`
Declares the older graphics-frame parser’s state containers: raw buffer timing cache, phase-event variant state, and display track map. Important symbols are `CreateBufferEvent`, `CreatePhaseEvent`, and `InsertPhaseSlice`, which separate direct event visualization from synthesized phase visualization. Integration role is Android graphics pipeline reconstruction for legacy event format. Study note: the variant-based state machine makes expected event transitions explicit.
