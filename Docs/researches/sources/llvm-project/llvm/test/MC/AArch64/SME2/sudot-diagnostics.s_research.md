# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sudot-diagnostics.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sudot-diagnostics.s`
Purpose: negative coverage for `sudot`.
Important symbols/configuration: validates ZA select register range, row offset range, lane index range `[0,3]`, and restricted indexed-vector register range `z0..z15`.
Dependencies/integration: parser validation for dot-product instructions with grouped byte vectors and optional lane-indexed scalar source.
Risks/study notes: this file shows the two distinct operand families for `sudot`: plain vector third operand and indexed vector-lane third operand.
