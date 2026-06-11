# Research: sources/perfetto/src/trace_processor/containers/BUILD.gn

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/containers/BUILD.gn`
- Build file for reusable trace-processor container primitives plus their tests/benchmarks.
- Important configuration: `perfetto_component("containers")` exposes headers publicly for Bazel strict-header compatibility; source currently only `string_pool.cc`.
- Dependencies: default deps, protozero headers, trace_processor proto zero target, base.
- Integration role: packaging boundary for low-level data structures used by multiple higher-level subsystems.
- Risks/study notes: many headers are header-only utilities, so ABI surface is wider than the compiled source set suggests.
