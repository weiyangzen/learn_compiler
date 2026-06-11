# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vinterp_err.s

Source group: `group-006770-20b9f68b9b0e`
Grouped report: `Docs/researches/groups/group-006770-20b9f68b9b0e_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vinterp_err.s`
- Purpose: same negative VINTERP validation as above, but for `+real-true16`.
- Important coverage: rejects SGPR/literal sources for f32 forms and for true16 half-lane forms like `v1.l`/`v3.l`, including low-half destinations `v0.l`.
- Important config: run on both `gfx1100` and `gfx1200`, which makes this a shared semantic contract rather than a single-chip quirk.
- Dependencies/integration: verifies the assembler enforces VGPR-only source classes even when true16 syntax is enabled.
- Risks/study notes: this complements the positive `gfx11_asm_vinterp.s`; together they define both the accepted syntax surface and the hard operand boundaries.
