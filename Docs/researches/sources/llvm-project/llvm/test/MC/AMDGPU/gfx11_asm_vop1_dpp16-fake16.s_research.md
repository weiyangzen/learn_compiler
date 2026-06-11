# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop1_dpp16-fake16.s

Source group: `group-006770-20b9f68b9b0e`
Grouped report: `Docs/researches/groups/group-006770-20b9f68b9b0e_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop1_dpp16-fake16.s`
- Purpose: positive DPP-variant encoding test for fake16 VOP1 instructions.
- Important config: `-real-true16` plus both wavefront sizes; uses DPP suffixed forms implicitly through modifiers on base mnemonics.
- Important symbols: DPP controls `quad_perm`, `row_half_mirror`, `row_mirror`, `row_ror`, `row_share`, `row_shl`, `row_shr`, `row_xmask`, `row_mask`, `bank_mask`, `bound_ctrl`, and `fi`; source modifiers like `-|v127|` are also checked.
- Dependencies/integration: validates parsing and encoding of the DPP operand bundle for fake16 VOP1 ops such as `v_ceil_f16`, `v_exp_f16`, `v_floor_f16`, `v_log_f16`, `v_rcp_f16`, `v_rsq_f16`, and `v_sqrt_f16`.
- Risks/study notes: this file is mainly about the extra DPP control word, not the arithmetic ops themselves. It also shows canonical printing behavior: default masks are often printed explicitly, while `bound_ctrl` only appears when non-default.
