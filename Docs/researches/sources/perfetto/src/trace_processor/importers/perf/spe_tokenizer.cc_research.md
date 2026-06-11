# Research: sources/perfetto/src/trace_processor/importers/perf/spe_tokenizer.cc

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/spe_tokenizer.cc`
- Purpose: tokenizes AUX SPE byte streams into individual SPE records, timestamps them, and feeds them into the sorter backed by `SpeRecordParserImpl`.
- Key symbols: inner `SpeStream` derives from `AuxDataStream`; `ProcessRecord` scans buffered bytes until end/timestamp packets; `Emit` derives perf time from timestamp cycles or `AuxRecord::sample_id`, then converts to trace time.
- Dependencies/integration: depends on AUX infrastructure (`AuxStream`, `AuxRecord`, `ItraceStartRecord`), `ClockTracker`, `StatsTracker`, and trace sorter.
- Risks/study notes: loss or itrace-start clears buffered partial records; records without timestamp fall back to `max_timestamp()` if no sample-id time exists; tokenizer trusts prior validation for record structural safety.
