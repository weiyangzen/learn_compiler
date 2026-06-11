# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1251_asm_vop2_err.s

Source group: `group-006813-6a24d0982314`
Grouped report: `Docs/researches/groups/group-006813-6a24d0982314_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1251_asm_vop2_err.s`
- Purpose: negative coverage for invalid DPP modifiers on the same `gfx1251` VOP2/DP-ALU instruction set.
- Important symbols/config: single `not llvm-mc` run with `GFX1251-ERR`; invalid forms include `dpp8:[...]`, `quad_perm:[...]`, unsupported instruction/opcode families (`v_mul_u64`, `v_fmamk_f64`, `v_fmaak_f64`) with `row_share`.
- Dependencies/integration: exercises parser validation and diagnostic text, especially `"DP ALU dpp only supports row_share"` versus generic `"not a valid operand"`.
- Risks: error tests are brittle because they depend on caret position and exact wording; overlap between “unsupported instruction” and “unsupported modifier” logic could change which error fires first.
- Study notes: useful boundary map for DP-ALU DPP16 support: DPP8 and quad perm are rejected, and only a narrow opcode subset accepts `row_share`.
