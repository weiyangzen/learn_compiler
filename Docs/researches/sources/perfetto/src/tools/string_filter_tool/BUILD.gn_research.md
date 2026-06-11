# Research: sources/perfetto/src/tools/string_filter_tool/BUILD.gn

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/tools/string_filter_tool/BUILD.gn`
- Host-tool build definition for `string_filter_tool`.
- Important configuration: links protobuf-full, generated `TraceConfig`, textproto parser, protozero message/string filtering libraries.
- Integration role: packages both string-only and whole-trace filtering modes into a host executable.
- Risks/study notes: `testonly = true`; build ties the tool to trace config schema and filtering bytecode support.
