# Research: sources/perfetto/src/trace_processor/importers/perf/aux_data_tokenizer.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/aux_data_tokenizer.cc`
Purpose: defines the base AUX-stream tokenizer plumbing and the dummy fallback implementation. Important symbols: `AuxDataTokenizer`/`AuxDataStream` destructors, `DummyAuxDataTokenizer::InitializeAuxDataStream`, and `DummyAuxDataStream::{OnDataLoss,Parse,NotifyEndOfStream,OnItraceStartRecord}`. Dependencies/integration: used by `AuxStreamManager` and created by `PerfTracker` when no concrete AUX tokenizer is registered for a given `AUXTRACE_INFO` type. Risks/study notes: unknown AUX data is silently ignored except for stats increments (`perf_aux_lost`, `perf_aux_ignored`), so unsupported trace types degrade by dropping data rather than partially parsing it.
