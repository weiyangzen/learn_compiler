# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_wmma.s

Source group: `group-006803-c1bcabf6bbeb`
Grouped report: `Docs/researches/groups/group-006803-c1bcabf6bbeb_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_wmma.s`
Purpose: mixed positive/negative test for GFX11 WMMA instructions under wave32 and wave64 modes. It checks both encoding and rejection behavior.

Important symbols/configuration: four RUN lines split `-mattr=+wavefrontsize32` and `+wavefrontsize64`, with separate `W32/W64` encoding checks and `W32-ERR/W64-ERR` diagnostic checks. Covered instructions include `v_wmma_f32_16x16x16_f16`, `..._bf16`, `v_wmma_f16_16x16x16_f16`, `v_wmma_bf16_16x16x16_bf16`, `v_wmma_i32_16x16x16_iu8`, and `..._iu4`. It tests accumulator tuple widths, literal acceptance only in the accumulator input, `op_sel`, `neg_lo/neg_hi`, and `clamp`.

Dependencies/integration role: exercises assembler operand-shape validation plus feature-gated encoding differences by wavefront mode. This is ABI/tooling relevant because register tuple width changes with wave mode.

Risks: register ranges are mode-dependent, so any change in tuple sizing or parser acceptance will break many lines. The test also encodes that some modifiers are valid only for certain WMMA families: `op_sel` works for f16/bf16 data-path forms but is rejected for f32 accumulation forms and integer forms.

Study notes: the file is effectively a compatibility matrix. Wave32 generally expects larger destination tuples than wave64 for the same mnemonic, and error cases show that source operands must remain VGPR tuples while only the final accumulator operand may take a scalar literal.
