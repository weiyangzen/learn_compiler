# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmls-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmls-diagnostics.s`
- Diagnostic twin of `fmla-diagnostics.s` for subtracting multiply-add `fmls`.
- Covers invalid predicates, width mismatches, restricted vector register ranges for indexed form, lane bounds, and predicated-`movprfx` incompatibility before indexed form.
- Risk is divergence from `fmla`; this file enforces identical operand-shape rules with a different opcode.
