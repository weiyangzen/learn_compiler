# Research: sources/perfetto/src/trace_processor/importers/systrace/systrace_trace_parser.h

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/importers/systrace/systrace_trace_parser.h`
Purpose: declares the chunked systrace trace reader state machine.

Important symbols/configuration: `ParseState` enum, `partial_buf_` for cross-chunk reassembly, tokenizer/parser members, and sorter stream.

Dependencies/integration: implements `ChunkedTraceReader`; tied to trace sorting and the systrace line parser stack.

Risks: stateful parsing means bugs can depend on chunk boundaries; `OnPushDataToSorter` and `OnEventsFullyExtracted` are no-ops, so flushing relies on surrounding infrastructure.

Study notes: compact declaration; most behavior lives in `.cc`.
