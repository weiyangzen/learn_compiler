# Research: sources/perfetto/src/trace_processor/plugins/to_ftrace/BUILD.gn

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/to_ftrace/BUILD.gn`
Purpose: build rule for the `TO_FTRACE` plugin. Important config: large dep set including ftrace proto zero headers, descriptor metadata, args utilities, storage, and tables. Integration role: packages a serializer from normalized trace rows back to human-readable ftrace/systrace lines. Risk: dependency sprawl signals strong coupling to trace schema and kernel event descriptors.
