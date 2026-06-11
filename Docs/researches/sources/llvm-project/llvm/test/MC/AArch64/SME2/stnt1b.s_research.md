# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/stnt1b.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/stnt1b.s`
Purpose: positive coverage for non-temporal byte stores `stnt1b`.
Important symbols/configuration: same operand matrix as `st1b`, but opcode low bits differ and the mnemonic changes to `stnt1b`.
Dependencies/integration: tests distinct SME2 store opcode selection while reusing the same addressing/list grammar.
Risks/study notes: good file for confirming non-temporal variants share syntax but not encodings.
