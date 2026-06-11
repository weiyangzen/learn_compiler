# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop1_dpp16-fake16.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop1_dpp16-fake16.s`
Fake16 DPP16 coverage for gfx1170 VOP1 FP8/BF8 converters, specifically `quad_perm` plus explicit `row_mask`/`bank_mask` combinations. Its role is to show these new instructions participate in legacy DPP16 encoding space, with risk centered on pretty-printer normalization of default masks.
