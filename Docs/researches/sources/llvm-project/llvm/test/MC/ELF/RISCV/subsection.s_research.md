# Research: sources/llvm-project/llvm/test/MC/ELF/RISCV/subsection.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/RISCV/subsection.s`
Purpose: negative test for `.subsection` expressions involving label differences, with and without relaxation. Important symbols are `a/b/c/d`, a relaxable `call foo@plt`, and checks distinguishing “cannot evaluate subsection number” from out-of-range negative constants; integration is expression evaluability under relaxation, with risk around silently folding relocatable differences.
