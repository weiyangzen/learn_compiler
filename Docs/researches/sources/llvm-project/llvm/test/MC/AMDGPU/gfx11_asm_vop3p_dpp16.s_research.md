# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3p_dpp16.s

Source group: `group-006792-819124932f22`
Grouped report: `Docs/researches/groups/group-006792-819124932f22_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3p_dpp16.s`
Purpose: positive coverage for GFX11 VOP3P instructions combined with DPP16-style lane-permute modifiers.

Important symbols/configuration: both wave sizes are exercised via `-mattr=+wavefrontsize32` and `+wavefrontsize64`, so the test asserts these encodings are wave-size agnostic. It checks canonical `_e64_dpp` printing and DPP controls such as `quad_perm`, `row_ror`, `row_mask`, `bank_mask`, `bound_ctrl`, and `fi`. Covered opcodes are `v_dot2_f32_f16`, `v_fma_mix_f32`, and `v_fma_mixhi_f16`, with regular VOP3P modifiers like `neg_lo`, `neg_hi`, `op_sel_hi`, and `clamp`.

Dependencies: assembler support for GFX11 DPP encodings, plus canonical printer expansion from base mnemonic input to `_e64_dpp` output.

Integration role: validates the interaction boundary between VOP3P encoding and DPP16 control-word encoding, including canonical defaulted fields such as `row_mask:0xf`/`bank_mask:0xf`.

Risks: canonical output includes defaulted DPP fields that were omitted in the input, so tests are sensitive to printer defaults. Only a few opcodes are sampled, so other VOP3P+DPP16 combinations rely on shared backend logic rather than direct test coverage.

Study notes: compare input and checked output carefully; much of the value here is confirming which omitted DPP defaults the printer reconstructs.
