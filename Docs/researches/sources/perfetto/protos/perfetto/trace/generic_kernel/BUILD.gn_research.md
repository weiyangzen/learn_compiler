# Research: sources/perfetto/protos/perfetto/trace/generic_kernel/BUILD.gn

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/generic_kernel/BUILD.gn`
GN target defining a `perfetto_proto_library("@TYPE@")` over three generic-kernel proto sources. It imports the shared `proto_library.gni` template and has no deps, so this package is intentionally self-contained. Study note: generic-kernel protos are being split into their own build unit rather than folded into Linux ftrace schemas.
