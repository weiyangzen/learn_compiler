# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3p_dpp16.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3p_dpp16.s`
Purpose: positive DPP16 coverage for VOP3P dot4 instructions.

Important symbols/configuration: tests `v_dot4_f32_*` with DPP16 controls such as `quad_perm`, `row_shr`, `row_shl`, `row_ror`, `row_mirror`, `row_half_mirror`, `row_share`, `row_xmask`, `row_mask`, `bank_mask`, `bound_ctrl`, and `fi`.

Dependencies/integration: validates that DPP16 forms print as `*_e64_dpp` and that dot4 instructions accept vector-only operands while still supporting DPP control fields.

Risks/study notes: unlike generic VOP3P packed ops, these DPP16 dot4 forms have strict operand legality; the companion error file documents those constraints.
