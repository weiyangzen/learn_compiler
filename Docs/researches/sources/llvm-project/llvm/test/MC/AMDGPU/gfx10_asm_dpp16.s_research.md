# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_dpp16.s

Source group: `group-006756-34e2d4c87008`
Grouped report: `Docs/researches/groups/group-006756-34e2d4c87008_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_dpp16.s`
- Purpose: exhaustive encoding test for GFX10 DPP16 syntax across wave32/wave64 modes, unary and binary VOPs, carry-chain forms, `fi`, masks, bounds control, and row/quad operations.
- Important symbols/config: `RUN` lines split `W32` vs `W64` encoding/diagnostic expectations; the file covers DPP selectors (`quad_perm`, `row_*`, `row_share`, `row_xmask`), `row_mask`, `bank_mask`, `bound_ctrl`, `fi`, many VOP1/VOP2/VOPC-like forms, and wave-size-sensitive operands using `vcc_lo` vs `vcc`.
- Integration/risk/study notes: this is a dense assembler conformance matrix for the DPP16 encoder, valuable for understanding exact bit placement of selector fields and wave-mode operand legality. The risk is maintainability: the file is enormous and highly repetitive, so a format or encoding rule change can cascade into many fragile updates.
