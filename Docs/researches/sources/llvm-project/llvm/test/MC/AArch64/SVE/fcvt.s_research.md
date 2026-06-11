# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fcvt.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcvt.s`
- Positive assembler/object/disassembler test for cross-width `fcvt` vector conversions among `.h/.s/.d`.
- Encodings verify all legal source/destination width pairings; `movprfx` sequences confirm the instruction is legal after both predicated and unpredicated prefix moves.
- Integration role is ABI/tooling-facing: it locks down emitted opcodes and round-trip disassembly for SVE/SME-gated conversions.
