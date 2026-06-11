# Research: sources/perfetto/src/trace_processor/importers/proto/packet_sequence_state_generation.cc

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/packet_sequence_state_generation.cc`
- Purpose: implements immutable generation transitions for first state, packet loss, incremental-state clear, and new defaults.
- Key symbols: `CreateFirst`, `OnPacketLoss`, `OnIncrementalStateCleared`, `OnNewTracePacketDefaults`.
- Dependencies/integration: delegates interval-scoped semantics to `IncrementalState`.
- Risks/study notes: comments document the central design constraint: old generations may stay pinned by the sorter, so transitions must never mutate prior generations or shared state incorrectly.
