# Research: sources/perfetto/protos/perfetto/trace/BUILD.gn

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/BUILD.gn`
Purpose: top-level build graph for trace protos. Important config: splits sources into `proto_sources_non_minimal` and `proto_sources_minimal`, exposes grouped targets `zero`, `lite`, `cpp`, generates descriptors via `perfetto_proto_library("@TYPE@")`, and has a heavy optional `merged_trace_@TYPE@` syntax-check target. Dependencies: many subdirs (`android`, `chrome`, `etw`, `ftrace`, etc.), plus `../config` and `../protovm`. Integration role: central assembly point controlling which proto generators run and which descriptor roots are exported. Risks/study: adding a proto to the wrong list changes binary size and transitive linkage; `@TYPE@` expansion and separate minimal/non-minimal targets are important build conventions.
