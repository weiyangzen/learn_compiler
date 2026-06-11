# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vinterp.s

Source group: `group-006770-20b9f68b9b0e`
Grouped report: `Docs/researches/groups/group-006770-20b9f68b9b0e_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vinterp.s`
- Purpose: positive encoding test for GFX11 `v_interp_*` instructions.
- Important coverage: `v_interp_p10_f32`, `v_interp_p2_f32`, `v_interp_p10_f16_f32`, `v_interp_p2_f16_f32`, and RTZ variants, including explicit `wait_exp:5` and implicit canonical `wait_exp:0`.
- Important symbols: sign modifiers on individual sources (`-v1`, `-v2`, `-v3`), half-register operands (`v1.l`, `v3.l`), and low-half destinations (`v0.l`) for packed 16-bit forms.
- Dependencies/integration: checks 64-bit instruction encodings and canonical pretty-printing for interpolation ops on `gfx1100`.
- Risks/study notes: good file for learning how modifier bits map onto later encoding bytes and how true16 syntax changes operand spelling without changing the overall VINTERP instruction shape.
