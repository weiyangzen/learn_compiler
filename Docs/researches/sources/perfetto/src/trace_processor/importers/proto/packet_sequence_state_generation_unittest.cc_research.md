# Research: sources/perfetto/src/trace_processor/importers/proto/packet_sequence_state_generation_unittest.cc

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/packet_sequence_state_generation_unittest.cc`
- Purpose: regression coverage for generation lifetime/refcount semantics, especially around packet loss, defaults changes, and custom-state sharing/reset behavior.
- Key symbols: tests `NoUseAfterFreeWhenIntermediateGenDies`, `IncrementalStateClearedPreservesThreadDescriptor`, `OnPacketLossDoesNotMutatePinnedGeneration`, `OnPacketLossPreservesPinnedOptInCustomState`, `OnPacketLossSharesNonOptInCustomState`.
- Dependencies/integration: uses real `TrackEventSequenceState` and `ProfilePacketSequenceState` classes to assert opt-in vs non-opt-in packet-loss semantics.
- Risks/study notes: these tests encode the core memory-safety contract after the back-pointer refactor; they are important for future changes to `IncrementalState` ownership.
