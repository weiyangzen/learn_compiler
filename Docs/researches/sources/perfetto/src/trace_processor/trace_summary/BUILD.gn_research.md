# Research: sources/perfetto/src/trace_processor/trace_summary/BUILD.gn

Source group: `group-007538-cc9150536e7f`
Grouped report: `Docs/researches/groups/group-007538-cc9150536e7f_research.md`

## `sources/perfetto/src/trace_processor/trace_summary/BUILD.gn`
- Purpose: GN build definition for trace-summary sources, generated descriptor, unit tests, and optional integration tests.
- Important configuration: guarded by `assert(enable_perfetto_trace_processor_sqlite)`. Optional zlib dependency is added when `enable_perfetto_zlib` is true; integration tests are gated by `enable_perfetto_integration_tests`.
- Targets: `source_set("trace_summary")`, generated descriptor target `gen_cc_trace_summary_descriptor`, `source_set("unittests")`, optional `source_set("integrationtests")`.
- Dependencies: protobuf zero-copy targets, TP util/descriptors/text conversion, SQL generator, test support, zlib.
- Integration role: packages both classic `summary.*` and newer `summarizer.*` implementations into the trace processor build.
- Risks/study notes: build file shows the summary subsystem depends on SQLite-backed TP and optionally zlib compression behavior from `summary.cc`.
