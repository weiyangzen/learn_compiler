# Research: sources/perfetto/protos/perfetto/trace_summary/file.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace_summary/file.proto`
Purpose: wrapper schemas for trace-summary specs and outputs. Important symbols: `TraceSummarySpec` with repeated `metric_spec`, `query`, `metric_template_spec`, and `TraceSummary` with repeated `metric_bundles` plus key/value `metadata`. Dependencies: imports structured-query and `v2_metric.proto`. Integration role: input/output envelope for trace summarization RPCs. Risks/study: comments require all fields in `TraceSummarySpec` to be non-packed repeated for concatenation semantics.
