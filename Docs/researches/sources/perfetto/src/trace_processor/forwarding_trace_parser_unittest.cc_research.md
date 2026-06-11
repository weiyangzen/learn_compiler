# Research: sources/perfetto/src/trace_processor/forwarding_trace_parser_unittest.cc

Source group: `group-007501-c085c3be97d0`
Grouped report: `Docs/researches/groups/group-007501-c085c3be97d0_research.md`

## `sources/perfetto/src/trace_processor/forwarding_trace_parser_unittest.cc`
- Purpose: unit tests for trace-type guessing heuristics rather than parser forwarding behavior proper.
- Important symbols/tests: `GuessTraceType_*` cases for empty input, JSON variants, ninja logs, HTML/systrace markers, proto, Fuchsia, and a BMP negative case.
- Dependencies: `GuessTraceType`/`TraceType` and GTest/GMock.
- Integration role: protects format-sniffing logic that gates reader selection in `ForwardingTraceParser::Init`.
- Risks: tests cover detection prefixes only; they do not exercise sorting-mode selection, context forking, clock setup, or error propagation.
- Study notes: HTML detection is intentionally case-insensitive and permissive; malformed/partial JSON arrays like `"[{\""` are treated as JSON traces.
