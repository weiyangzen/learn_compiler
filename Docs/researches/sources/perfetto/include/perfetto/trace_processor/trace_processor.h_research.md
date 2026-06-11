# Research: sources/perfetto/include/perfetto/trace_processor/trace_processor.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/trace_processor/trace_processor.h`
Main public abstract interface for full trace processing: ingestion, SQL, metrics, metatracing, file registration, state reset, summary APIs, and experimental summarizer creation. Important symbols include `CreateInstance`, parsing/flush/finalization methods, `ExecuteQuery`, `RegisterSqlPackage`, `Summarize`, metatrace controls, metric v1 functions, and `CreateSummarizer`; it derives from `TraceProcessorStorage`. Dependencies include most trace-processor public types plus `trace_processor_storage.h` and `trace_blob_view.h`; integration role is the top-level embedder entry point. Risks/study notes: this header exposes multiple generations of APIs simultaneously, so callers need to distinguish stable vs experimental/deprecated surfaces, and several methods carry lifecycle constraints (`NotifyEndOfFile`, no active iterators during `RestoreInitialTables`).
