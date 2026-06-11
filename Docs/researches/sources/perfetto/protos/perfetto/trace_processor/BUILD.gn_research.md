# Research: sources/perfetto/protos/perfetto/trace_processor/BUILD.gn

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace_processor/BUILD.gn`
Purpose: declares trace-processor RPC/serialization-related proto libraries. Important config: main target uses generators `cpp`, `lite`, `zero`, depends on common/sql/trace_summary, and sources are expanded from `trace_processor_protos`; additional targets generate `stack.descriptor` and a zero-only `metrics_impl` schema. Integration role: build-time assembly for trace-processor binary interfaces and internal serialization. Risks/study: generator choices matter because some schemas are descriptor-only or protozero-only.
