# Research: sources/llvm-project/llvm/test/TableGen/BitOffsetDecoder.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/BitOffsetDecoder.td`
Purpose: decoder-side counterpart to `BigEncoder`, verifying correct bit extraction and shifting for immediates with offsets and multipart layouts. Important defs are `foo`, `bar`, `biz`, and `baz`, where `baz` also uses a custom `DecoderMethod`. Role: validates `fieldFromInstruction` emission and shift offsets in disassembler code. Risk/study note: custom decoder operands must still receive the correctly reconstructed raw value.
