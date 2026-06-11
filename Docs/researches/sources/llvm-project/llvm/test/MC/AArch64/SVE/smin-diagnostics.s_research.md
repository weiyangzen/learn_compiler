# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/smin-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/smin-diagnostics.s`
Negative `smin` twin to `smax-diagnostics`; it checks the same immediate range, restricted predicate, and predicated-`movprfx` hazard behavior. Integration role is symmetry coverage for the min opcode.
