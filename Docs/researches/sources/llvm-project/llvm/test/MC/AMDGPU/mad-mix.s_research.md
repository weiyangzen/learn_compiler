# Research: sources/llvm-project/llvm/test/MC/AMDGPU/mad-mix.s

Source group: `group-006896-9eedc8a52ee9`
Grouped report: `Docs/researches/groups/group-006896-9eedc8a52ee9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/mad-mix.s`
Encoding and rejection test for GFX9 `v_mad_mix_*` instructions. It validates exact encodings for `v_mad_mix_f32`, `v_mad_mixlo_f16`, and `v_mad_mixhi_f16` under source modifiers (`abs`, negation), `clamp`, and selector modifiers (`op_sel`, `op_sel_hi`), while ensuring unsupported GPUs (`gfx904`, `gfx906`) reject them. Important configuration is the split between `GFX9-MADMIX` encoding checks and `GFX9-FMAMIX-ERR` diagnostics. Study note: this file is useful for understanding how mixed-precision operand selectors are packed into encoding bits.
