# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sqcvtn.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sqcvtn.s`
Purpose: positive coverage for `sqcvtn` encodings and round-trip disassembly.
Important symbols/configuration: tests `.b <- {*.s-*}` and `.h <- {*.d-*}` forms, with `CHECK-ENCODING`, `CHECK-INST`, missing-feature rejection, and `<unknown>` decode when SME2 is disabled.
Dependencies/integration: touches assembler, disassembler, encoding tables, and instruction printer canonical spacing.
Risks/study notes: this is a paired “narrowing” counterpart to `sqcvt`; compare opcode low-bit differences against `sqcvtun`/`sqrshrn` families.
