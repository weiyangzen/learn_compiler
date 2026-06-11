# Research: sources/perfetto/src/trace_processor/importers/proto/profile_packet_sequence_state_unittest.cc

Source group: `group-007515-82c9442b31b7`
Grouped report: `Docs/researches/groups/group-007515-82c9442b31b7_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/profile_packet_sequence_state_unittest.cc`
- Purpose: validates deduplication and correctness of mapping/frame/callstack reconstruction for sequence-local profile state.
- Key symbols: `HeapProfileTrackerDupTest` fixture, helper methods `InsertMapping`/`InsertFrame`/`InsertCallsite`, tests `Mapping`, `Frame`, `Callstack`, `SourceMappingPath`, and `Functional`; helper `FindCallstack`.
- Dependencies/integration: instantiates real `TraceStorage`, `MachineTracker`, `MappingTracker`, `StackProfileTracker`, and `PacketSequenceStateGeneration`, so tests exercise real interning/dedup paths rather than mocks.
- Risks/study notes: coverage is strongest around dedup and mapping-path construction; it does not directly exercise malformed allocation correction paths from `AddAllocation`.
