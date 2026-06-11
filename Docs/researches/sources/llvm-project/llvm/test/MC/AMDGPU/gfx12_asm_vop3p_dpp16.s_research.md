# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3p_dpp16.s

Source group: `group-006844-b43dfc6fb12c`
Grouped report: `Docs/researches/groups/group-006844-b43dfc6fb12c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3p_dpp16.s`
- Purpose: positive encoding test for VOP3P instructions combined with DPP16 modifiers.
- Important configuration: `gfx1200` is tested under both wave32 and wave64. Unlike the DPP8 VOP3CX file, this suite focuses on VOP3P opcodes plus DPP row/quad controls.
- Important symbols/patterns: `quad_perm`, `row_share`, `row_xmask`, `row_ror`, `row_shl`, `row_shr`, `row_mirror`, `row_half_mirror`, `row_mask`, `bank_mask`, `bound_ctrl`, `fi`; also mixed-FMA DPP forms.
- Dependencies: assembler support for DPP16 syntax and packing of DPP control words into extended VOP3P encodings.
- Integration role: regression layer for the interaction between packed arithmetic opcodes and DPP16 lane-permutation controls.
- Risks: operand legality is only partially represented here; illegal SGPR/immediate combinations are deferred to `dpp16_err`. Coverage is selective rather than exhaustive across all VOP3P opcodes.
- Study notes: DPP16 adds a second control payload after the base VOP3P encoding. The printed canonical form always expands implicit defaults such as `row_mask:0xf` and `bank_mask:0xf`.
