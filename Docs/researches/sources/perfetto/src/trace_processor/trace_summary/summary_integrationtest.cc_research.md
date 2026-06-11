# Research: sources/perfetto/src/trace_processor/trace_summary/summary_integrationtest.cc

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/trace_summary/summary_integrationtest.cc`
- Purpose: integration tests for `Summarize(...)` over trace-summary specs, mostly validating textproto expansion, bundle formation, interned dimensions, query transforms, and output compression behavior.
- Important symbols: `TraceSummaryTest`, `RunSummarize`, `RunSummarizeBinary`, custom matchers `EqualsIgnoringWhitespace` and `HasSubstrIgnoringWhitespace`; test fixtures create a `TraceProcessor`, call `NotifyEndOfFile()`, and load `kTraceSummaryDescriptor` into `DescriptorPool`.
- Dependencies/integration: exercises `summary.h`, descriptor loading, `TraceProcessor`, textproto spec parsing, grouping/query semantics, and optional zlib compression via `TraceSummaryOutputSpec`.
- Risks/study notes: coverage is broad on spec semantics but mostly string-matches serialized output, so ordering/format changes can break tests; key behavioral contracts visible here are duplicate-dimension enforcement, template expansion from `inner_query_id`, auto-bundling rules, null-row skipping, interned-dimension pruning, transform-aware `sql.column_names`, and zlib feature-gated behavior.
