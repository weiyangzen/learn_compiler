# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/umin-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/umin-diagnostics.s`
Negative test for `umin`, structurally mirroring `umax-diagnostics.s`: immediate bounds `[0,255]`, restricted predicates, and predicated-`movprfx` hazard on the immediate form. It exists to lock the unsigned-min variant separately from max despite near-identical operand rules.
