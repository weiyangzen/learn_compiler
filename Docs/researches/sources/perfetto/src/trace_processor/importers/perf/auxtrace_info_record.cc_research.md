# Research: sources/perfetto/src/trace_processor/importers/perf/auxtrace_info_record.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/auxtrace_info_record.cc`
Purpose: parses `PERF_RECORD_AUXTRACE_INFO`. Important symbols: `AuxtraceInfoRecord::Parse`, which reads `type`, `reserved`, and the remaining payload bytes. Dependencies/integration: `PerfTracker::CreateAuxDataTokenizer` keys off `type`; the rest of the payload is tokenizer-specific opaque data. Risks/study notes: there is no semantic validation of `type` or payload contents at this layer.
