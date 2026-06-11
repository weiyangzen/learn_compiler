# Research: sources/perfetto/src/trace_processor/importers/perf/auxtrace_record.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/auxtrace_record.cc`
Purpose: parses `PERF_RECORD_AUXTRACE` metadata describing raw AUX payload blocks. Important symbols: `AuxtraceRecord::Parse` and overflow validation on `offset + size`. Dependencies/integration: consumed immediately by `PerfDataTokenizer`, which then reads exactly `size` bytes and hands both record and data to `AuxStreamManager`. Risks/study notes: parsing assumes on-disk layout matches the C++ struct exactly.
