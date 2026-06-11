# Research: sources/perfetto/src/trace_processor/importers/perf/aux_stream_manager.h

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/aux_stream_manager.h`
Purpose: declares stream-reconstruction state for perf AUX handling. Important symbols: `AuxStream::Type`, `ConvertTscToPerfTime`, internal queues for outstanding records and auxtrace chunks, tokenizer registry fields, and optional `time_conv_`. Dependencies/integration: ties together `AuxDataTokenizer`, `PerfTracker`, `StatsTracker`, and `TraceProcessorContext`. Risks/study notes: the enum includes `kThreadBound`, but the visible manager only creates CPU-bound streams; thread-bound AUX handling is not implemented in this subset.
