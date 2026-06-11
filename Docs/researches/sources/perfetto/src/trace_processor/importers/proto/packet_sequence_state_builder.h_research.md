# Research: sources/perfetto/src/trace_processor/importers/proto/packet_sequence_state_builder.h

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/packet_sequence_state_builder.h`
- Purpose: mutable builder that advances packet-sequence generations as interned messages, packet-loss events, defaults, and incremental-state resets arrive.
- Key symbols: `InternMessage`, `UpdateTracePacketDefaults`, `OnPacketLoss`, `OnIncrementalStateCleared`, `IsIncrementalStateValid`, `current_generation`.
- Dependencies/integration: owns a `RefPtr<PacketSequenceStateGeneration>` and is the only visible mutator of generation state.
- Risks/study notes: initial `packet_loss_` is `true`, so state starts invalid until a clear/reset packet is observed; default updates create a new generation without clearing interned data.
