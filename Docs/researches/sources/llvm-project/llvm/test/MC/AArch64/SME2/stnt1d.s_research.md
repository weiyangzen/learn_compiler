# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/stnt1d.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/stnt1d.s`
Purpose: positive tests for non-temporal doubleword stores `stnt1d`.
Important symbols/configuration: includes `lsl #3` register-offset addressing and VL-scaled immediates for 2-vector and 4-vector lists.
Dependencies/integration: same store parser/disassembler path as `st1d`, but for NT opcode space.
Risks/study notes: compare directly with `st1d.s`; the structural sameness makes accidental opcode aliasing easier to spot.
