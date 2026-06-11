# Research: sources/perfetto/src/trace_processor/importers/proto/profile_packet_sequence_state.h

Source group: `group-007515-82c9442b31b7`
Grouped report: `Docs/researches/groups/group-007515-82c9442b31b7_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/profile_packet_sequence_state.h`
- Purpose: declares the sequence-local heap/profile compatibility state and its data model.
- Key symbols: source-ID typedefs; `SourceMapping`, `SourceFrame`, `SourceCallstack`, `SourceAllocation`; private `SourceAllocationIndex` hash key; caches for `strings_`, `mappings_`, `frames_`, `callstacks_`; correction maps `seen_callstacks_`, `alloc_correction_`, `free_correction_`.
- Dependencies/integration: inherits `PacketSequenceStateGeneration::CustomState`, so instances are attached to packet-sequence generations rather than global parser state.
- Risks/study notes: comments explain a key backward-compatibility detail: old Android Q profile packets “interned” mappings/frames/callstacks locally instead of using shared `InternedData`.
