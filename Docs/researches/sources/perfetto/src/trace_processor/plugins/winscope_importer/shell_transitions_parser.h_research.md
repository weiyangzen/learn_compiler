# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/shell_transitions_parser.h

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/shell_transitions_parser.h`
- Purpose: declares shell transition parsing entry points.
- Important symbols: `ParseTransition`, `ParseHandlerMappings`, member `args_parser_`.
- Dependencies: Winscope context and `ProtoToArgsParser`.
- Integration role: small parser wrapper invoked by the broader Winscope importer.
- Risks: none beyond relying on external tracker lifecycle for eventual flush.
- Study notes: no local state besides parser/context, so most semantics live in `ShellTransitionsTracker`.
