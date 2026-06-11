# Research: sources/perfetto/src/trace_processor/plugins/ancestor/ancestor.h

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/ancestor/ancestor.h`
Minimal plugin entrypoint exposing only `ancestor::RegisterPlugin()`. Integration role is decoupling callers from implementation classes while enforcing registration-before-plugin-set construction. No logic here; main study note is that actual table-function types live in the `_impl.h/.cc` pair.
