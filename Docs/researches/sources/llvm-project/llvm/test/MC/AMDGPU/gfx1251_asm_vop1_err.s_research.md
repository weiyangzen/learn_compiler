# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1251_asm_vop1_err.s

Source group: `group-006812-248ee5c7562e`
Grouped report: `Docs/researches/groups/group-006812-248ee5c7562e_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1251_asm_vop1_err.s`
- Purpose: negative `gfx1251` test for invalid DPP forms on the same DP-ALU VOP1 instruction family covered by the positive file.
- Important symbols/configuration: `not llvm-mc -mcpu=gfx1251 -filetype=null` with `GFX1251-ERR`; instructions mirror the positive set but use unsupported modifiers like `dpp8`, `quad_perm`, or unsupported ops with `row_share`.
- Coverage focus: rejecting `dpp8` entirely for these instructions, rejecting `quad_perm` with a dedicated “DP ALU dpp only supports row_share” message, and rejecting `row_share` on unrelated FP64 ops like `v_rcp_f64`, `v_rsq_f64`, `v_sqrt_f64`.
- Dependencies/integration role: narrows the accepted `gfx1251` DPP surface so that enabling DPP for some VOP1 DP-ALU instructions does not accidentally generalize to all DPP syntaxes or all FP64 VOP1 ops.
- Risks: message text is semantically distinct across failure modes, so backend unification of diagnostics could break the test even if legality remains correct.
- Study notes: read alongside `gfx1251_asm_vop1_dpp16.s`; together they define the exact supported subset: row-share style DPP for selected DP-ALU VOP1 ops, but not `dpp8`, not `quad_perm`, and not arbitrary FP64 unary instructions.
