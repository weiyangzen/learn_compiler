# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/mla-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/mla-diagnostics.s`
Purpose: negative tests for indexed `mla`, covering restricted lane-source register ranges (`z0..z7` or `z0..z15` depending on width), lane bounds, and predicated MOVPRFX incompatibility. Integration role is semantic coverage for lane-indexed integer multiply-accumulate. Study note: the diagnostics expose a width-dependent restricted-register rule that differs from the generic “invalid operand” style used elsewhere.
