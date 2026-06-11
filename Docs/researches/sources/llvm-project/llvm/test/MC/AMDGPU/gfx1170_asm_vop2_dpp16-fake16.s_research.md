# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop2_dpp16-fake16.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop2_dpp16-fake16.s`
Extensive fake16 DPP16 matrix for gfx1170 `v_{max,min}_num_{f16,f32}`, exercising `quad_perm`, `row_mirror`, `row_half_mirror`, `row_shl/shr/ror`, `row_share`, `row_xmask`, `row_mask`, `bank_mask`, `bound_ctrl`, and `fi`. It is effectively the format reference for DPP16 control encoding on these ops, with risk in the sheer number of print-normalization cases.
