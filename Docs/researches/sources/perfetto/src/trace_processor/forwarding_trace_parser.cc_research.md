# Research: sources/perfetto/src/trace_processor/forwarding_trace_parser.cc

Source group: `group-007501-c085c3be97d0`
Grouped report: `Docs/researches/groups/group-007501-c085c3be97d0_research.md`

## `sources/perfetto/src/trace_processor/forwarding_trace_parser.cc`
- Purpose: front-door parser multiplexer that detects trace type, configures sorting/clock context, instantiates the right `ChunkedTraceReader`, and forwards streamed blobs to it.
- Important symbols: `ConvertSortingMode`, `GetMinimumSortingMode`, `ForwardingTraceParser::Init`, `Parse`, `OnPushDataToSorter`, `OnEventsFullyExtracted`.
- Dependencies: trace-type guessing, reader registry, trace sorter, clock tracker, process tracker, trace-file tracker, and context forking. Uses builtin clock IDs from `builtin_clock.pbzero.h`.
- Integration role: central orchestration layer between raw input blobs and per-format readers. It enforces high-level policy such as full-sort requirements for many text/container formats and per-format global clock selection.
- Risks: parsing semantics depend heavily on `GetMinimumSortingMode`; adding a new trace type requires updating this switch and the clock-selection switch or behavior will be wrong. File-id special-case for nested ninja logs rejects containment. Context forking versus reuse for containers is subtle and correctness-critical.
- Study notes: proto traces add a deferred BOOTTIME identity sync rather than setting the global clock immediately; other formats set global clocks directly. Non-container traces get a forked per-trace context, while containers parse in the input context.
