# Research: sources/perfetto/protos/perfetto/trace/power/BUILD.gn

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/power/BUILD.gn`
Purpose: declares the `perfetto/trace/power` proto library via `perfetto_proto_library("@TYPE@")`. Important config: depends on `../../common:@TYPE@` and compiles four power-related schemas. Integration role: build glue that makes these messages available to trace producers/readers. Risk/study note: changes here affect codegen visibility and transitive descriptor contents, not runtime behavior directly.
