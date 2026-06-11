# Research: sources/perfetto/src/trace_processor/importers/proto/frame_timeline_event_parser.cc

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/frame_timeline_event_parser.cc`
Parses Android `FrameTimelineEvent` packets into expected/actual slice tracks, connects surface-to-display flows, and annotates slices with present/jank/prediction metadata. Key helpers validate enums, translate jank bitmasks into readable strings/tags, and classify display-vs-surface jank causes; `cookie_map_` pairs begin/end records across events, while `display_token_to_surface_slice_` later wires flows. Dependencies span process, slice, flow, track compression, stats, and many pre-interned arg keys/string labels. Risks: parser is heavily stateful, assumes surface frames precede display frames, treats out-of-range enum values as parser errors, and can retain state until matching end events arrive.
