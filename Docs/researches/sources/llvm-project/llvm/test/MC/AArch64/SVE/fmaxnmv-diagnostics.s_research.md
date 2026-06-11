# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmaxnmv-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmaxnmv-diagnostics.s`
- Negative test for horizontal reduction `fmaxnmv`.
- Validates that result operands must be scalar FP registers (`h/s/d`), predicates must be bare `p0..p7`, and the instruction is incompatible with preceding `movprfx`.
- Integration role is guarding a reduction-form syntax that differs materially from the vector-vector arithmetic family.
