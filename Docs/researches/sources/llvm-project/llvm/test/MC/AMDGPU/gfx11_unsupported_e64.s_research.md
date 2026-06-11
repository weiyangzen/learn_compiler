# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_unsupported_e64.s

Source group: `group-006803-c1bcabf6bbeb`
Grouped report: `Docs/researches/groups/group-006803-c1bcabf6bbeb_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_unsupported_e64.s`
Purpose: negative test for specific instructions whose e64 form is rejected on GFX11.

Important symbols/configuration: only two cases, `v_dot2c_f32_f16_e64` and `v_swap_b32_e64`, both expecting `e64 variant of this instruction is not supported`.

Dependencies/integration role: minimal targeted regression coverage for variant gating where the base instruction family may still be legal in non-e64 form.

Risks: because the file is tiny, it likely captures previously regressed edge cases rather than broad policy; removing or altering these checks weakens coverage disproportionately.

Study notes: the narrow scope suggests these were important corner cases in encoding selection or mnemonic alias handling.
