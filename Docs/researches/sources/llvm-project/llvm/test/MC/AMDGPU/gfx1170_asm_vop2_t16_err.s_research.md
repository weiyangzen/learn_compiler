# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop2_t16_err.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop2_t16_err.s`
Negative true16 legality test ensuring certain `.l/.h` VOP2/DPP operands are invalid in `e32`/DPP forms when register 255 participates in prohibited positions. The important contract is the precise `invalid operand for instruction` locations; this file complements promotion tests by showing where the assembler must reject instead of silently rewriting.
