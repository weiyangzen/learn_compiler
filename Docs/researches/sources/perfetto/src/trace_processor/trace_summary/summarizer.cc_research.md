# Research: sources/perfetto/src/trace_processor/trace_summary/summarizer.cc

Source group: `group-007538-cc9150536e7f`
Grouped report: `Docs/researches/groups/group-007538-cc9150536e7f_research.md`

## `sources/perfetto/src/trace_processor/trace_summary/summarizer.cc`
- Purpose: incremental/lazy structured-query summarizer implementation. It tracks query specs, dependency invalidation, lazy materialization into temporary TP tables/views, and exposes query metadata/results.
- Important symbols: `ExtractInnerQueryIds`, `SummarizerImpl::ShouldUseView`, `UpdateSpec`, `CollectDependencies`, `PrepareGenerator`, `MaterializeQuery`, `GenerateStandaloneSql`, `DropTableOrView`, `DropAll`, `Query`.
- Behavior/configuration: chooses `VIEW` only for simple pass-through sources without `group_by`/`order_by`; everything else materializes as `TABLE`. Query identity is based on FNV hash of raw proto bytes. Materialized names are namespaced as `_exp_mat_<summarizer-id>_<counter>`.
- Dependencies: `TraceProcessor` SQL execution, `StructuredQueryGenerator`, descriptor pool text conversion, `PerfettoSqlStructuredQuery`/`TraceSummarySpec` protos, wall-clock timing, flat hash maps.
- Integration role: backs the newer `TraceProcessor::CreateSummarizer` API and supports reusing previously materialized results via synthetic “table-source” structured queries.
- Risks: dependency extraction is manual and recursive across many proto fields; new structured-query fields can break invalidation if not added here. `PrepareGenerator` includes modules/preambles globally and caches included modules across updates, which is efficient but stateful. Errors are latched into `QueryState.error`, disabling retries unless spec changes.
