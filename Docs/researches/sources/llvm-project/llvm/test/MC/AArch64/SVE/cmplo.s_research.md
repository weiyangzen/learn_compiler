# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cmplo.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmplo.s`
Positive `cmplo` coverage showing same-width register forms canonicalize to `cmphi` with reversed operands, while mixed-width and immediate cases remain `cmplo`. The integration role is protecting alias emission and decode symmetry between compare-lower and compare-higher instruction families.
