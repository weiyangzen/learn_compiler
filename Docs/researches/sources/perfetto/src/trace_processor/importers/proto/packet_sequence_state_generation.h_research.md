# Research: sources/perfetto/src/trace_processor/importers/proto/packet_sequence_state_generation.h

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/packet_sequence_state_generation.h`
- Purpose: represents the exact per-sequence state snapshot associated with one tokenized packet/defaults interval.
- Key symbols: `thread_descriptor`, `LookupInternedMessage`, `GetTracePacketDefaults`, `GetTrackEventDefaults`, `GetCustomState`, `IsIncrementalStateValid`.
- Dependencies/integration: wraps `IncrementalState` plus optional `InternedMessageView` for `trace_packet_defaults`; heavily used by tokenizers/parsers.
- Risks/study notes: validity bit is intentionally preserved per generation for sorter-pinned packets; comments describe the split between interval-scoped and defaults-scoped state.
