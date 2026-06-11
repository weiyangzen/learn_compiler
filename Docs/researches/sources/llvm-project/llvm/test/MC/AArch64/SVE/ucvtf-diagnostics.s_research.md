# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ucvtf-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ucvtf-diagnostics.s`
Negative test for predicated unsigned-int-to-float conversion `ucvtf`, primarily validating permitted width ladders and restricted predicates. It shows that not every source/destination pair is legal: some widening/narrowing combinations are explicitly rejected even though source and destination are both scalable registers.
