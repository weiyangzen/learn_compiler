# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vinterp_err-fake16.s

Source group: `group-006770-20b9f68b9b0e`
Grouped report: `Docs/researches/groups/group-006770-20b9f68b9b0e_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vinterp_err-fake16.s`
- Purpose: negative VINTERP operand-class test when `-real-true16` is active, run on both `gfx1100` and `gfx1200`.
- Important coverage: SGPR and literal operands are rejected in all three source positions for `v_interp_p10_f16_f32`, `v_interp_p10_f32`, `v_interp_p2_f16_f32`, and `v_interp_p2_f32`.
- Important config: `--implicit-check-not=error:` plus strict whitespace means it is validating exact single diagnostics, not just failure.
- Dependencies/integration: confirms that even in fake16 mode, VINTERP sources remain VGPR-only.
- Risks/study notes: cross-GPU duplication suggests the rule is intended to stay stable across multiple generations; exact column checks make this sensitive to parser formatting changes.
