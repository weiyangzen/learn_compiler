# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/faminmax-diagnoctics.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/faminmax-diagnoctics.s`
Purpose: negative diagnostics for SME2 list-based `famax`/`famin`. Important failures are wrong operand element widths and invalid vector-list ranges/alignment for 2-vector and 4-vector forms. Dependencies/integration: `llvm-mc -mattr=+sme2,+faminmax`. Risks/study notes: filename has a typo (`diagnoctics`), but content is standard negative coverage.
