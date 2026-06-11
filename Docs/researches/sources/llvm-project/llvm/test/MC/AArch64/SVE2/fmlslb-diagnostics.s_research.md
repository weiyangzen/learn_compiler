# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlslb-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlslb-diagnostics.s`
Purpose: negative tests for `fmlslb`, the subtracting counterpart to `fmlalb`. It validates lane source range, lane bounds, width legality, and MOVPRFX hazard handling. Integration role is matcher/validator coverage for lane-form fused multiply-subtract long. Study note: the diagnostics are intentionally parallel to the `fmlal*` family, which helps spot inconsistencies in backend operand constraints.
