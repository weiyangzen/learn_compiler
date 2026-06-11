# Research: sources/perfetto/src/traced/probes/system_info/BUILD.gn

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/system_info/BUILD.gn`
Defines the build target for the `system_info` probe and its tests. Key deps are tracing core, perfetto base extensions, config/system-info C++ protos, trace/system-info pbzero protos, base, and common helpers; test target adds generated system-info trace protos and tracing test support. Integration role is only build wiring in this subset; no implementation is shown here, so behavior cannot be inferred further from the provided files.
