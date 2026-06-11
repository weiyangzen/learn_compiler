# Research: sources/perfetto/src/trace_processor/importers/ninja/ninja_log_parser.h

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/ninja/ninja_log_parser.h`
Purpose: declares the chunked Ninja log parser and documents the intended mapping from build logs to Perfetto traces. Important symbols: `NinjaLogParser`, nested `Job`, `Parse`, `OnPushDataToSorter`, `header_parsed_`, `jobs_`, and `log_`. Dependencies/integration: inherits `ChunkedTraceReader` and depends on `TraceProcessorContext` via the implementation. Risks/study notes: the class comment promises per-invocation process separation and calls out recompact limitations, but the visible `.cc` currently only materializes one synthetic process and infers concurrency globally.
