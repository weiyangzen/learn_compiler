# Research: sources/perfetto/src/trace_processor/importers/perf/perf_data_tokenizer.h

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/perf_data_tokenizer.h`
Purpose: declares the perf-data tokenizer state machine and its persistent parsing buffers. Important symbols: `ParsingState`, `ParsingResult`, feature bookkeeping, `pending_records_without_timestamp_`, `buffered_comm_records_`, `min_timestamp_`, `current_auxtrace_`, and `aux_manager_`. Dependencies/integration: implements `ChunkedTraceReader` and feeds `Record` objects into a `TraceSorter::Stream<Record>`. Risks/study notes: the header makes the deferred-record strategy explicit; ordering and timestamp semantics are therefore a key study point when following later record parsing.
