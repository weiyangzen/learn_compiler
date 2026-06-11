# Research: sources/perfetto/src/tools/ftrace_proto_gen/BUILD.gn

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/tools/ftrace_proto_gen/BUILD.gn`
Purpose: build graph for the ftrace proto generator, its library, and unit tests. Important config is host-only executable `ftrace_proto_gen`, `source_set("lib")`, and protobuf/format-parser dependencies; integration role is code generation for ftrace proto schemas and descriptor tables.
