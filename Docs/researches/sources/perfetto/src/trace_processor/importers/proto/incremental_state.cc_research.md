# Research: sources/perfetto/src/trace_processor/importers/proto/incremental_state.cc

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/incremental_state.cc`
- Purpose: implements per-incremental-state storage for interned data, thread descriptors, and shareable custom per-sequence state across packet generations.
- Key symbols: `IncrementalState::CreateSuccessor`, `CreateAfterPacketLoss`, `GetInternedMessageView`, `InternMessage`, `CustomState::~CustomState`.
- Dependencies/integration: used by `PacketSequenceStateGeneration`; depends on `TraceProcessorContext`, stats tracking, proto decoding, `TraceBlobView`, and `InternedMessageView`.
- Risks/study notes: packet-loss behavior is nuanced: interned data is copied forward, non-opt-in `CustomState`s are shared, opt-in ones are cleared in the successor; duplicate interning is only `DCHECK`-validated by byte equality.
