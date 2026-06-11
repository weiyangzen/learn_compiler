# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop1_dpp8-fake16.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop1_dpp8-fake16.s`
Fake16 DPP8 coverage for gfx1170 FP8/BF8 VOP1 converters, testing both ascending and descending `dpp8` lane maps. It integrates as positive proof that the new opcodes work with DPP8 encodings and that the emitted encodings preserve the exact lane pattern.
