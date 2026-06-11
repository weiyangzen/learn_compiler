# Research: sources/perfetto/src/trace_processor/importers/perf_text/perf_text_event.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/perf_text/perf_text_event.h`
- Purpose: defines the event object passed from tokenizer to sorter/parser for perf text stack samples.
- Key fields: optional `comm`, `tid`, optional `pid`, and resolved `callsite_id`.
- Integration role: compact carrier between `PerfTextTraceTokenizer` and `PerfTextTraceParser`.
- Study notes: `alignas(8)` suggests attention to sorter/storage friendliness, though no behavior is attached.
