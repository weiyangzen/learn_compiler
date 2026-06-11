# Research: sources/perfetto/src/trace_processor/metrics/metrics_unittest.cc

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/metrics_unittest.cc`
Purpose: unit-tests templating and proto-building behavior for metrics.

Important symbols/configuration: tests for `TemplateReplace`, primitive fields, nested messages, repeated fields, null/empty repeated behavior, and enum handling by integer or string name.

Dependencies/integration: uses synthetic `DescriptorPool`/`ProtoDescriptor` objects rather than full generated descriptors.

Risks: tests cover builder semantics well but not `RunMetric` execution or end-to-end SQL metric computation.

Study notes: valuable for understanding the blob-wrapped `ProtoBuilderResult` convention and supported type mappings.
