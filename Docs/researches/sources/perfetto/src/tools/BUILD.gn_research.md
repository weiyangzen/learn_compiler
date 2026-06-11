# Research: sources/perfetto/src/tools/BUILD.gn

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/tools/BUILD.gn`
Purpose: top-level build orchestration for Perfetto host/utility tools. Important config is `assert(enable_perfetto_tools)`, the `tools` group, host-tool `copy_protoc`, optional Linux/Android executables, and `tracing_proto_extensions*` targets; integration role is assembling binary tooling rather than runtime library code; study note: `copy_protoc` normalizes `out/protoc` location across host-only vs mixed host/target builds.
