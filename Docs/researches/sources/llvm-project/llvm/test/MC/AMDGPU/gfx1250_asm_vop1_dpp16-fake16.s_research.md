# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop1_dpp16-fake16.s

Source group: `group-006806-ed2951a839a0`
Grouped report: `Docs/researches/groups/group-006806-ed2951a839a0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop1_dpp16-fake16.s`
Purpose: DPP16 modifier coverage for new gfx1250 VOP1 instructions in fake16 mode. Important symbols are `quad_perm`, `row_mirror`, `row_half_mirror`, `row_shl`, `row_shr`, `row_ror`, `row_share`, `row_xmask`, `row_mask`, `bank_mask`, `bound_ctrl`, and `fi`; gfx1200 rejects all of these opcodes as unsupported. Dependencies are gfx1250 DPP encoding support and canonical `_dpp` printer output. Integration role: verifies that newly added VOP1 instructions participate in DPP16 forms with correct control-bit packing. Risk/study note: this file is dense but systematic; it is best read as a matrix of opcode family × DPP control mode.
