# Research: sources/perfetto/protos/perfetto/trace/profiling/BUILD.gn

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/profiling/BUILD.gn`
Purpose: declares the profiling proto library. Important config: imports `proto_library.gni`, depends on `../../common:@TYPE@`, and includes ART, heap, profile, deobfuscation, and smaps schemas. Integration role: central build aggregation for profiling packet types referenced by `TracePacket`. Risk/study note: source list determines what lands in generated bindings and descriptors.
