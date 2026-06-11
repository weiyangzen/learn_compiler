# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/trn2-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/trn2-diagnostics.s`
Negative counterpart to `trn1-diagnostics.s`, covering the same bad kinds, widths, operand counts, register-class mismatches, and `movprfx` hazards for `trn2`. The file mainly ensures the high-half transpose variant shares the same validation envelope.
