# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_wmma_w32_err.s

Source group: `group-006812-248ee5c7562e`
Grouped report: `Docs/researches/groups/group-006812-248ee5c7562e_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_wmma_w32_err.s`
- Purpose: negative companion to the WMMA wave32 feature file, validating illegal operands, invalid modifier values, bad tuple sizes, and out-of-range enum fields on `gfx1250`.
- Important symbols/configuration: `not llvm-mc -triple=amdgcn -mcpu=gfx1250 %s -filetype=null`; checks use `GFX1250-ERR` with many exact caret placements.
- Coverage focus: rejecting SGPR accumulators where VGPR tuples are required, rejecting unsupported immediates like `3.0`/`128`, validating allowed `neg_lo`/`neg_hi` bit positions, constraining `index_key`, constraining matrix format names/values, and enforcing tuple sizes implied by `MATRIX_FMT_*`.
- Dependencies/integration role: guards the operand validator for WMMA/SWMMA syntax, complementing the positive encoding file by pinning failure modes before encoding selection.
- Risks: diagnostic specificity is high, so parser normalization or enum-printing changes can cause noisy failures; several cases rely on implicit defaults for matrix formats, making them sensitive to default-policy changes.
- Study notes: the tuple-size checks near the end are particularly informative because they expose how matrix format selection changes required VGPR group width for A/B operands.
