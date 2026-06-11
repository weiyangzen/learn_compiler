# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop2_dpp16.s

Source group: `group-006863-fff29239ce82`
Grouped report: `Docs/researches/groups/group-006863-fff29239ce82_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop2_dpp16.s`
- Purpose: MC assembler/encoder regression test for GFX13 VOP2 instructions using DPP16 syntax. It checks both accepted assembly spellings and exact emitted bytes, plus mode-specific rejections.
- Important configuration: all `RUN` lines target `llvm-mc -triple=amdgcn -mcpu=gfx1310 -mattr=+real-true16` and split coverage by `+wavefrontsize32` vs `+wavefrontsize64`. `FileCheck` prefixes `GFX13`, `W32`, `W64`, `W32-ERR`, and `W64-ERR` separate common success cases from wave-size-dependent legality.
- Important symbols and forms: this file exercises many VOP2 ops in `_dpp` form, especially `v_add_*`, `v_sub*`, `v_mul*`, `v_fmac*`, `v_cndmask_b32`, bitwise ops, min/max, shifts, and packed-convert aliases. DPP16 selectors covered are `quad_perm`, `row_mirror`, `row_half_mirror`, `row_shl`, `row_shr`, `row_ror`, `row_share`, and `row_xmask`, with control fields `row_mask`, `bank_mask`, `bound_ctrl`, and `fi`.
- Dependencies/integration role: depends on the AMDGPU MC parser/encoder, DPP16 operand parsing, wavefront-mode validation, and alias normalization such as `v_add_co_ci_u32` assembling as `v_add_co_ci_u32_dpp` and `v_cvt_pkrtz_f16_f32` normalizing to `v_cvt_pk_rtz_f16_f32_dpp`. The byte checks make this a binary-encoding contract test, not just a syntax test.
- Risks: wave-size legality is easy to regress because `vcc_lo` forms are accepted only in `wavefrontsize32`, while `vcc` forms are accepted only in `wavefrontsize64`; this file hard-codes that split for carry/condition-code instructions. DPP control bits are densely encoded, so changes in field packing would break many lines at once. There is also duplicated `v_mul_dx9_zero_f32` coverage, which is harmless but adds maintenance noise.
- Study notes: the successful lines show defaulted DPP16 state explicitly in the disassembly (`row_mask:0xf bank_mask:0xf`), so the printer canonicalizes omitted defaults. `row_xmask` cases are the best examples for locating how `bound_ctrl` and `fi` alter the high control bytes.
