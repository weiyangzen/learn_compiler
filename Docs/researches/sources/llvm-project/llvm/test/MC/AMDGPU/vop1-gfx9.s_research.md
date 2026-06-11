# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop1-gfx9.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop1-gfx9.s`
- Purpose: Positive GFX9 coverage for VOP1 additions such as `v_cvt_norm_*`, `v_sat_pk_u8_i16`, `v_screen_partition_4se_b32`, and `v_swap_b32`.
- Important symbols/config: Uses inline/literal immediates, high SGPRs like `s101`, and `v255`; non-GFX9 targets are expected to reject all these ops.
- Dependencies: GFX9 VOP1 opcode table, literal/immediate handling, and target gating.
- Integration role: Documents the set of VOP1 instructions introduced or exposed on GFX9 and their accepted operand classes.
- Risks: Some tests rely on fallback spelling normalization (`v_swap_b32_e32` printing as `v_swap_b32`), which is brittle if naming policy changes.
- Study notes: Good reference for which VOP1 innovations arrived specifically with GFX9 rather than VI.
