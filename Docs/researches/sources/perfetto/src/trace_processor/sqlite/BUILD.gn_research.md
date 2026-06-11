# Research: sources/perfetto/src/trace_processor/sqlite/BUILD.gn

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/sqlite/BUILD.gn`
Purpose: GN build definition for SQLite support in trace processor plus tests and optional benchmarks.

Important symbols/configuration: `assert(enable_perfetto_trace_processor_sqlite)` gates the whole subtree. `source_set("sqlite")` includes connection/state-manager/source utilities and publicly re-exports `bindings`. Unit tests target module state manager, SQL source, and sqlite utils. Benchmarks build only when `enable_perfetto_benchmarks`.

Dependencies/integration: links SQLite itself, trace processor metatrace/core types/importers/storage, protobuf zero-copy trace descriptors, and profile builder utilities.

Risks/study notes: `bindings` are header-only but treated as a public dependency of the core SQLite layer.
