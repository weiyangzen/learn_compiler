# Research: sources/perfetto/src/trace_processor/importers/proto/profile_packet_sequence_state.cc

Source group: `group-007515-82c9442b31b7`
Grouped report: `Docs/researches/groups/group-007515-82c9442b31b7_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/profile_packet_sequence_state.cc`
- Purpose: stores per-sequence compatibility state for older heap/profile packets and commits allocation deltas into normalized storage.
- Key symbols: `SetProfilePacketIndex` detects missing packets; `AddString`/`AddMapping`/`AddFrame`/`AddCallstack` rebuild local interned objects; `StoreAllocation`, `CommitAllocations`, `FinalizeProfile`; core allocation logic lives in `AddAllocation`; `FindOrInsertCallstack` falls back to shared `StackProfileSequenceState`.
- Dependencies/integration: uses `MappingTracker`, `StackProfileTracker`, `ProcessTracker`, `StatsTracker`, `TraceStorage`, and `BuildId`; it converts legacy per-packet interned heap-profile data into global mappings/frames/callsites and heap allocation table deltas.
- Risks: state reset timing matters because `FinalizeProfile` clears local maps; allocation correction logic is nontrivial and compensates for stack garbage collection/reuse; malformed monotonicity causes indexed `heapprofd_malformed_packet` stats and dropped rows; ART heap is special-cased to suppress free rows.
- Study notes: the important invariant is that storage keeps deltas, while producers often send cumulative snapshots.
