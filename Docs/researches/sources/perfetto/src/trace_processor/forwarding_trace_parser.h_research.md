# Research: sources/perfetto/src/trace_processor/forwarding_trace_parser.h

Source group: `group-007501-c085c3be97d0`
Grouped report: `Docs/researches/groups/group-007501-c085c3be97d0_research.md`

## `sources/perfetto/src/trace_processor/forwarding_trace_parser.h`
- Purpose: declaration of the forwarding parser implementing `ChunkedTraceReader`.
- Important symbols: constructor `(TraceProcessorContext*, tables::TraceFileTable::Id)`, overrides for `Parse`, `OnPushDataToSorter`, `OnEventsFullyExtracted`, and accessor `trace_type()`.
- Dependencies: `ChunkedTraceReader`, `TraceBlobView`, `TraceType`, trace-file table ID type, and status support.
- Integration role: public internal façade used by higher layers to consume arbitrary trace bytes without selecting a parser upfront.
- Risks: `trace_context_` is a raw pointer owned elsewhere; lifetime assumptions rely on context management outside this class.
- Study notes: state machine is simple: unknown type initially, initialize on first `Parse`, accumulate `trace_size_`, then finalize trace-file tracking in `OnEventsFullyExtracted`.
