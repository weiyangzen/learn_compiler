# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop2_t16_promote.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop2_t16_promote.s`
Positive complement to the previous error file: the same hard true16 cases are accepted by promoting to `_e64` or `_e64_dpp`, with explicit `op_sel:[1,1,1]` for high-half cases and no `_e32` left in output. It is a direct study guide for gfx1170 true16 promotion rules, especially around `v255`, DPP, and when operand pressure forces VOP3-style encodings.
