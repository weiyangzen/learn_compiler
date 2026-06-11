# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop2-fake16.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop2-fake16.s`
Broad fake16 positive encoding test for gfx1170 `v_max_num_*` and `v_min_num_*` in VOP2/VOP3 space, covering f16/f32/f64 and many operand classes including SGPRs, special scalar sources, inline constants, and literals. Important study points are that f16/f32 stay `e32` when legal, f64 uses long encodings, and the test also round-trips through disassembly.
