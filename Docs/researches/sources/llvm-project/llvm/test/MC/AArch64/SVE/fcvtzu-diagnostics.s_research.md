# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fcvtzu-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcvtzu-diagnostics.s`
- Negative semantic test for unsigned FP-to-integer conversion `fcvtzu`.
- Mirrors `fcvtzs-diagnostics.s`: rejects illegal `.h` narrowing from `.s/.d` and disallows restricted predicates outside `p0..p7`.
- Integration role is symmetry coverage for signed/unsigned conversion families.
