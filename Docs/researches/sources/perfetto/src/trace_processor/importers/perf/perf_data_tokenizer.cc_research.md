# Research: sources/perfetto/src/trace_processor/importers/perf/perf_data_tokenizer.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/perf_data_tokenizer.cc`
Purpose: this is the main chunked parser for `perf.data`, implementing header parsing, attr-table parsing, record tokenization, AUX data handling, feature-section parsing, and sorter emission. Important symbols: the `ParsingState` machine, `ParseHeader/ParseAttrs/SeekRecords/ParseRecords/ParseAuxtraceData/ParseFeatureSections/ParseFeatures`, `ParseRecord`, `MaybePushRecord`, `Process*Record` helpers, and `ExtractTraceTimestamp`. Dependencies/integration: orchestrates `PerfInvocation`, `AttrsSectionReader`, `PerfTracker`, `AuxStreamManager`, `TraceSorter`, `ClockTracker`, `MetadataTracker`, and feature parsers. Risks/study notes: endianness is explicitly TODO/unhandled, records without timestamps are buffered and later assigned the minimum seen timestamp, `COMM` records are delayed until EOF, AUXTRACE payload handling currently copies data, and `ProcessItraceStartRecord` ignores the returned status from `aux_manager_.OnItraceStartRecord(...)` in the visible code.
