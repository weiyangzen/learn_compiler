# Research: sources/perfetto/protos/perfetto/trace_summary/v2_metric.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace_summary/v2_metric.proto`
Purpose: detailed specification and output format for “v2” trace metrics and metric templates. Important symbols: `TraceMetricV2Spec`, `DimensionSpec`, `MetricUnit`, `MetricPolarity`, `InternedDimensionSpec`, `TraceMetricV2TemplateSpec`, and output `TraceMetricV2Bundle` with row/value/dimension encodings plus interned-dimension bundles. Dependency: imports `structured_query.proto`. Integration role: core schema for trace-summary metric definitions and results, used by trace-processor summarization APIs. Risks/study: this is conceptually rich and heavily documented; dimension uniqueness, bundling, unit/polarity metadata, and advanced interned-dimension behavior are the main study areas.
