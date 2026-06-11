# Research: sources/perfetto/src/trace_processor/importers/perf_text/perf_text_trace_parser.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/perf_text/perf_text_trace_parser.h`
- Purpose: declares `PerfTextTraceParser` sorter sink.
- Key API: constructor and `Parse(int64_t, PerfTextEvent)`.
- State: only stores `TraceProcessorContext*`.
- Study notes: intentionally thin; all format-specific complexity lives in tokenizer.
