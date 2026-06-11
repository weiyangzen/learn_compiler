# Research: sources/perfetto/src/trace_processor/importers/proto/frame_timeline_event_parser.h

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/frame_timeline_event_parser.h`
Declares the full frame-timeline state machine and its cached string IDs. Important configuration is the two slice blueprints indirectly used by the implementation plus maps for cookies, deduplicated expected surface tokens, and pending display-token flow joins. Integration role is Android graphics trace parsing inside graphics modules. Study note: header shows the parser owns substantial cross-event state, not just stateless decode helpers.
