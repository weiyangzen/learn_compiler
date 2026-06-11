# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/lut-diagnostics.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/lut-diagnostics.s`
Purpose: negative diagnostics for SME2p1 `luti4` using `zt0`. Important failures are invalid destination vector-list shapes and invalid vector grouping counts for the source list. Dependencies/integration: `llvm-mc -mattr=+sme2p1,+sme-lutv2`. Risks/study notes: small but captures the special strided/grouped operand forms.
