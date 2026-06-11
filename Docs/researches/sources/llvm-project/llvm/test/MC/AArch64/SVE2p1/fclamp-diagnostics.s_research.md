# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fclamp-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fclamp-diagnostics.s`
Negative test for `fclamp`. It rejects element-width mismatches between destination and sources.

Integration role: simple parser validation for FP clamp. Study note: no predicates or immediates are involved, so width consistency is the whole contract here.
