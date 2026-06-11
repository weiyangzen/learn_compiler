# Research: sources/llvm-project/llvm/test/MC/AMDGPU/fma-mix.s

Source group: `group-006756-34e2d4c87008`
Grouped report: `Docs/researches/groups/group-006756-34e2d4c87008_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/fma-mix.s`
- Purpose: positive/negative test for GFX9 `v_fma_mix_*` instructions, ensuring they assemble on `gfx904/gfx906` and are rejected on `gfx900`.
- Important symbols/config: checked mnemonics are `v_fma_mix_f32`, `v_fma_mixlo_f16`, and `v_fma_mixhi_f16`; the file exercises source modifiers (`abs`, negation), `clamp`, `op_sel`, and `op_sel_hi`.
- Integration/risk/study notes: this is valuable because these mixed-precision forms have dense modifier encoding, and the file shows which bits move for abs/negate versus `op_sel`/`op_sel_hi`. The main risk is that only supported combinations are covered; malformed modifier combinations are not explored here.
