# Research: sources/perfetto/protos/perfetto/trace_processor/metrics_impl.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace_processor/metrics_impl.proto`
Purpose: internal wrapper/results schema for trace-processor metric-builder functions. Important symbols: `ProtoBuilderResult`, `RepeatedBuilderResult`, `SingleBuilderResult`. Integration role: internal implementation detail for metric proto construction, not public trace content. Risks/study: comments explicitly say consumers should not rely on this ABI.
