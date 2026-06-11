# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/st1h.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/st1h.s`
Assembler/disassembler coverage for legal SME `st1h` forms. It verifies horizontal and vertical encodings, alias spellings without braces, SME gating, unknown disassembly when SME is absent, and encode-disassemble round trips; operand samples demonstrate the halfword lane range and `lsl #1` addressing scale. Study note: tile index space shrinks to `za0/za1`, matching the narrower element width.
