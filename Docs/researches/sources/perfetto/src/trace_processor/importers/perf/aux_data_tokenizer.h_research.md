# Research: sources/perfetto/src/trace_processor/importers/perf/aux_data_tokenizer.h

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/aux_data_tokenizer.h`
Purpose: declares the abstraction layer for decoding AUX payload streams. Important symbols: abstract `AuxDataStream` and `AuxDataTokenizer`, plus dummy fallback classes. Dependencies/integration: tokenizer factories in `PerfTracker` return these objects, and `AuxStreamManager` drives them. Risks/study notes: the design supports per-stream initialization and out-of-band `ITRACE_START` events, but the dummy tokenizer uses one embedded stream object, so it is purely a discard sink rather than per-stream state.
