# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshlr.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshlr.s`
Positive `sqrshlr` encoding/disassembly test for legal predicated destructive forms and `movprfx` compatibility. Its integration role is to pin the opcode delta relative to `sqrshl` while reusing the same operand contract.
