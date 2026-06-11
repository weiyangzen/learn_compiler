# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop2_dpp16-fake16.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop2_dpp16-fake16.s`
Purpose: DPP16 coverage for VOP2-origin `v_max_num`/`v_min_num` instructions in fake16 mode, with round-trip checks.

Important symbols/configuration: exercises nearly the full DPP16 control space: `quad_perm`, `row_mirror`, `row_half_mirror`, `row_shl`, `row_shr`, `row_ror`, `row_share`, `row_xmask`, `row_mask`, `bank_mask`, `bound_ctrl`, and `fi`, plus arithmetic modifiers `mul`/`div`.

Dependencies/integration: ties the VOP3 DPP16 operand encoder to arithmetic modifier packing for both `f16` and `f32`.

Risks/study notes: good reference for DPP16 control encodings. Because fake16 omits `.l`/`.h`, it isolates DPP behavior from true16 op_sel behavior.
