# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop1-fake16.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop1-fake16.s`
Positive fake16 VOP1 coverage for new gfx1170 FP8/BF8 conversion instructions in `e32` form: `v_cvt_f32_{fp8,bf8}` and `v_cvt_pk_f32_{fp8,bf8}`. Study notes: source operands intentionally span SGPR, inline small integer, and VGPR; packed destination pairs like `v[2:3]` expose register-pair encoding rules.
