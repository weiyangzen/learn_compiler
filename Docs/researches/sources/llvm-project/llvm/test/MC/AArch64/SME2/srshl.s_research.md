# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/srshl.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/srshl.s`
Purpose: large positive coverage matrix for `srshl`.
Important symbols/configuration: spans `.b/.h/.s/.d`, 2-register and 4-register groups, scalar-vector third operand and grouped third operand, with canonical list formatting in `CHECK-INST`.
Dependencies/integration: stresses tuple parsing and opcode selection across many structurally similar forms.
Risks/study notes: very broad table-style coverage; useful for studying register-group syntax normalization and encoded grouping bits.
