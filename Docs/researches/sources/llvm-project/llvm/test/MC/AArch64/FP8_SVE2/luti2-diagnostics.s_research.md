# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/luti2-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/luti2-diagnostics.s`
Negative tests for `luti2` under `+sve2,+lut`, focused on lane ranges (`0..3` for `.b`, `0..7` for `.h`) and element-width consistency between destination, table list, and selector register. This is a good surface-syntax specification for the one-register table form `{zN.<ty>}`. Integration role is operand validation for LUT instructions; risk is mostly inconsistent lane diagnostics between byte and halfword modes.
