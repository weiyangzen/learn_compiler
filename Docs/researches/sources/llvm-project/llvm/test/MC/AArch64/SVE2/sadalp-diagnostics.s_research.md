# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sadalp-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sadalp-diagnostics.s`
Purpose: negative tests for predicated `sadalp`, ensuring the source is narrower than the destination, restricting predicates to `p0..p7`, and checking a special MOVPRFX hazard when the prefix element size differs from the instruction’s source size. Integration role is nuanced validator coverage for pairwise widening accumulate under predication. Study note: the last diagnostic is more specific than generic MOVPRFX errors and exposes element-size-sensitive unpredictability rules.
