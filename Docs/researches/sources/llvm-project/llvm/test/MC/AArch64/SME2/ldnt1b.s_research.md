# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/ldnt1b.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ldnt1b.s`
This file tests non-temporal byte loads `ldnt1b` with the same destination grouping and addressing modes as `ld1b`. The visible difference is the opcode family, not the operand grammar, so it serves as an opcode-isolation companion to `ld1b.s`. Because there is no diagnostics companion here, the file’s value is almost entirely in encoder/disassembler regression coverage.
