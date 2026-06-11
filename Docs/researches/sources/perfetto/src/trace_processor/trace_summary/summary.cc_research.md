# Research: sources/perfetto/src/trace_processor/trace_summary/summary.cc

Source group: `group-007538-cc9150536e7f`
Grouped report: `Docs/researches/groups/group-007538-cc9150536e7f_research.md`

## `sources/perfetto/src/trace_processor/trace_summary/summary.cc`
- Purpose: one-shot trace-summary/v2-metric computation pipeline. It parses summary specs, expands templates, generates SQL, executes shared queries, computes metric bundles/metadata, serializes output, and optionally compresses it.
- Important symbols: `ExpandMetricTemplates`, `WriteMetadata`, `GetDimensions*`, `WriteDimension`, `ValidateInternedDimensionSpecs`, `WriteInternedDimensionBundles`, `CreateQueriesAndComputeMetrics`, public `Summarize`.
- Configuration/build behavior: supports binary or textproto summary specs; output can be binary proto or textproto; optional zlib compression is guarded by `PERFETTO_ZLIB`.
- Dependencies: `StructuredQueryGenerator`, descriptor/textproto utilities, summary and structured-query pbzero schemas, Murmur hashing, TP iterator/SQL APIs, zlib.
- Integration role: this is the older “compute summary now” path used by `TraceProcessorImpl::Summarize`, distinct from the interactive/lazy `SummarizerImpl`.
- Risks: schema validation is strict and runtime-driven; mismatched dimension types/columns or duplicate bundle definitions fail late during execution. Temporary shared-query tables are created then dropped manually; cleanup after failure relies on the final drop loop running.
