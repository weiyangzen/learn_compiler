# Research: sources/perfetto/src/protozero/filtering/filter_bytecode_parser.cc

Source group: `group-007493-653779d4aadb`
Grouped report: `Docs/researches/groups/group-007493-653779d4aadb_research.md`

## `sources/perfetto/src/protozero/filtering/filter_bytecode_parser.cc`
- Purpose: implements bytecode loading, checksum verification, optional overlay merging, compact in-memory indexing, and hot-path field lookup.
- Important symbols/functions: `ParseAndVerifyChecksum`, `OverlayEntry`, `GetMessageIdForOverlay`, `Load`, `LoadInternal`, `Reset`, `Query`. Internal constants come from `filter_bytecode_common.h` and parser header constants.
- Core algorithm: decode varints into `words`; verify FNV checksum; parse overlay entries as triplets `[msg_index, field_word, argument]`; walk base bytecode message-by-message; store fields `<128` in direct-index slots and larger IDs as sorted ranges; merge overlay in sorted order with a two-pointer strategy.
- Integration role: this is the runtime representation used by `MessageFilter` and by `FilterUtil::PrintAsText` when filtering output. It is also the compatibility point for v54 overlay application.
- Dependencies: `PackedRepeatedFieldIterator`/proto utilities for varints, `FnvHasher` for checksums, Perfetto logging/macros, opcode constants from `filter_bytecode_common.h`.
- Risks: overlay ordering is strict and duplicates/unsorted entries are rejected; malformed nested/message/type opcodes fail load; range overlap detection assumes sorted input; `Query` is O(1) only for field IDs in the direct-index bucket and linear over range count otherwise.
- Study notes: the `field_state` encoding is easier to understand from `filter_bytecode_parser.h`; semantic-type extraction happens by embedding type bits into the stored `nested_msg_index` field space.
