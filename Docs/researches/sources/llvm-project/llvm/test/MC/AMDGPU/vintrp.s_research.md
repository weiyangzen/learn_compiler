# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vintrp.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vintrp.s`
- Purpose: Positive encoding coverage for classic interpolation instructions on SI and VI.
- Important symbols/config: Tests `v_interp_mov_f32`, `v_interp_p1_f32`, and `v_interp_p2_f32` with `p10/p20/p0` slots, `attrN.{x,y,z,w}`, and high attribute numbers like `attr32`.
- Dependencies: SI vs VI opcode tables (`c8` vs `d4` encodings) and interpolation operand parsing.
- Integration role: Baseline executable spec for legacy interpolation instruction forms before newer GFX11 `v_interp_*` family.
- Risks: Attribute-number/channel packing is compact and easy to misencode; SI/VI opcode-family split must remain stable.
- Study notes: Useful contrast with `vinterp*.s`: these are older `vintrp` forms with attribute syntax embedded directly.
