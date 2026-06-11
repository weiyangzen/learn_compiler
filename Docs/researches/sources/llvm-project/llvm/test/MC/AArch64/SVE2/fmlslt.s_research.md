# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlslt.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlslt.s`
Purpose: positive encode/decode tests for `fmlslt`, including vector-vector, lane-indexed, and legal unpredicated `movprfx` combinations. Standard SVE2/SME gating and unknown-fallback checks apply. Integration role is backend coverage for top-half fused multiply-subtract-long encoding. Study note: the `z7.h[7]` case verifies the upper lane boundary in a legal encoding.
