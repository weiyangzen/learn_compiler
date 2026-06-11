# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fminnmv-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fminnmv-diagnostics.s`
- Negative test for reduction `fminnmv`.
- Enforces bare restricted predicates, scalar FP result registers only, and `movprfx` incompatibility.
- Integration role is symmetry coverage with `fmaxnmv-diagnostics.s`.
