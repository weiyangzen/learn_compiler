# Research: sources/perfetto/src/trace_processor/importers/perf/spe_tokenizer.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/spe_tokenizer.h`
- Purpose: declares `SpeTokenizer`, the AUX-data tokenizer factory for SPE traces.
- Key API: static `Create`, `InitializeAuxDataStream`, and `OnEventsFullyExtracted`.
- State: stores `TraceProcessorContext*` and owned `AuxDataStream` instances.
- Study notes: header is minimal because most stateful logic lives inside the private `SpeStream` implementation in `.cc`.
