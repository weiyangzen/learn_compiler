# Research: sources/perfetto/src/trace_processor/importers/perf/aux_stream_manager.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/aux_stream_manager.cc`
Purpose: reconstructs ordered AUX data streams by matching `PERF_RECORD_AUX` metadata records with `PERF_RECORD_AUXTRACE` payload records, then forwards byte ranges to an `AuxDataStream`. Important symbols: `AuxStreamManager::{OnAuxtraceInfoRecord,OnAuxRecord,OnAuxtraceRecord,OnItraceStartRecord,FinalizeStreams}`, `GetOrCreateStreamForCpu`, `AuxStream::MaybeParse`, and `AuxtraceDataReader`. Dependencies/integration: depends on `PerfTracker` for tokenizer creation, `StatsTracker` for loss/collision/missing counters, `TimeConvRecord`, and `TraceBlobView` slicing. Risks/study notes: visible support is CPU-bound only, overlapping AUX/AUXTRACE ranges are treated as hard errors, data holes are converted into stats and `OnDataLoss` callbacks, and ordering correctness depends on monotonically increasing offsets per stream.
