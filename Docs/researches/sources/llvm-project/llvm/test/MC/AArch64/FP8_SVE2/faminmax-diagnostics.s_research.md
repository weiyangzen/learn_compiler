# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/faminmax-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/faminmax-diagnostics.s`
Negative tests for SVE2/SME2 `famin` and `famax`, mainly enforcing `p0..p7/m`, matching vector element widths, valid Z register numbers, and `movprfx` compatibility rules. The dual RUN lines with `+sve2,+faminmax` and `+sme2,+faminmax` confirm the same diagnostics through both feature entry points. This file integrates parser, operand validation, and movprfx hazard checking; risk is diagnostic churn because every error message is line-locked.
