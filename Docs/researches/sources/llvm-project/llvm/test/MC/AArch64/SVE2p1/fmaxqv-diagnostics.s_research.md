# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fmaxqv-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fmaxqv-diagnostics.s`
Negative test for `fmaxqv`, checking restricted predicates, destination register class, and invalid element width combinations.

Integration role: parser coverage for FP maximum reduction. Risk: diagnostics are duplicated across the family, so consistency matters if parser code is shared.
