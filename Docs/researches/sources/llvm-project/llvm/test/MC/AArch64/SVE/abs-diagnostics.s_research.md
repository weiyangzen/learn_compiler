# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/abs-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/abs-diagnostics.s`
Negative parser test for predicated `abs`, verifying element-width agreement, mandatory `/m` predicate suffix, and restricted predicate range `p0..p7`. It is small but important because these are generic SVE unary-predicated validation rules reused by many instructions.
