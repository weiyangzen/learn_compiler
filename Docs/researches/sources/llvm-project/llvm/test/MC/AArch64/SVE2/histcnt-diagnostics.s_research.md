# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/histcnt-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/histcnt-diagnostics.s`
Purpose: negative tests for `histcnt`, rejecting `.b/.h`, enforcing `/z` rather than `/m`, restricting predicates, and forbidding post-`movprfx` use. Integration role is validator coverage for histogram-count instructions, which are SVE2-only rather than SVE2/SME shared. Study note: the two MOVPRFX negatives make explicit that both predicated and plain prefixes are illegal here.
