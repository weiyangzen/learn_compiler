# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cnth-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cnth-diagnostics.s`
Negative parser test for `cnth`, covering invalid destination registers, `mul` immediate bounds, and invalid predicate-pattern operands. It is structurally identical to other scalar count diagnostics and helps ensure shared parser helpers stay consistent.
