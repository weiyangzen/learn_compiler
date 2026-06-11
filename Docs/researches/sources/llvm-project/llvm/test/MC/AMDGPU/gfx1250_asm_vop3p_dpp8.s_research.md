# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3p_dpp8.s

Source group: `group-006811-9788ec7b4e05`
Grouped report: `Docs/researches/groups/group-006811-9788ec7b4e05_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3p_dpp8.s`
- Purpose: targeted MC coverage for gfx1250 VOP3P instructions with DPP8 modifiers.
- Important configuration: same dual-run structure as the DPP16 test, with positive `gfx1250` encodings and negative `gfx1200` rejection.
- Important symbols: `v_fma_mix_f32_bf16`, `v_fma_mixhi_bf16`, `v_fma_mixlo_bf16`; DPP8 control `dpp8:[...]` plus `fi:1`, `clamp`, source abs/neg syntax, `op_sel`, and `op_sel_hi`.
- Dependencies: DPP8 operand parser, BF16 VOP3P encoder, and canonical printer that emits `_e64_dpp`.
- Integration role: ensures packed BF16 mix instructions can be encoded with lane-permute controls used by downstream codegen and binary tools.
- Risks: narrow instruction sample; no explicit malformed DPP8 diagnostics here; printer normalization could hide input spelling differences.
- Study notes: the test shows DPP8 forms preserve VOP3P source modifiers and selection bits, so DPP encoding is being layered on top of the normal VOP3P modifier model rather than replacing it.
