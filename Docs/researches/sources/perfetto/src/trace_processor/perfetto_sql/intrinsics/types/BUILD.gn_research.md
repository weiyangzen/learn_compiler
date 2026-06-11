# Research: sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/BUILD.gn

Source group: `group-007522-a7e9975f8977`
Grouped report: `Docs/researches/groups/group-007522-a7e9975f8977_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/BUILD.gn`
- Purpose: GN target defining the PerfettoSQL intrinsic custom-type headers packaged as source set `types`.
- Important configuration: guarded by `assert(enable_perfetto_trace_processor_sqlite)`; optional `symbolization_input.h` and LLVM symbolizer C API dependency are added only when `enable_perfetto_llvm_symbolizer` is enabled.
- Dependencies: `default_deps`, Perfetto base/basic-types, and `src/trace_processor/containers`; this makes the type aliases/structs available to intrinsic implementations without separate compilation units.
- Integration role: central registration point for custom value carrier types used by SQLite/PerfettoSQL intrinsics.
- Risks/study notes: because this is a header-only source set, ABI/layout stability of the structs matters to any code storing them in SQLite auxdata or custom-function state.
