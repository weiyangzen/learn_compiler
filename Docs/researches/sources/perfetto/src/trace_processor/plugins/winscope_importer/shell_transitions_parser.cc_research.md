# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/shell_transitions_parser.cc

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/shell_transitions_parser.cc`
- Purpose: parses shell transition protos, storing raw transition/search data, structured participant rows, and aggregated transition fields.
- Important symbols: `ParseTransition` writes raw proto to `WindowManagerShellTransitionProtosTable`, streams all fields into a tracker-backed args set, then sets timestamps/type/flags/handler/transaction ids and expands `changes()` into participant rows with rect tracking; `ParseHandlerMappings` populates handler-id/name mapping table.
- Dependencies: shell-transition pbzero protos, `ShellTransitionsTracker`, geometry/rect tracker, args parser, winscope proto-name mapping.
- Integration role: front-end parser that accumulates transition fragments across packets while also materializing queryable tables.
- Risks: participants are inserted per packet with no deduplication visible here; parse failures only affect stats; handler-mapping rows all store the enclosing blob’s base64, not per-mapping bytes.
- Study notes: comments clarify split responsibilities: raw proto retention for search, tracker for incremental field accumulation.
