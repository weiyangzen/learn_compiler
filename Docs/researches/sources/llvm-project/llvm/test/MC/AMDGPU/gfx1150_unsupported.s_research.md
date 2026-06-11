# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1150_unsupported.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1150_unsupported.s`
Negative feature gate proving gfx1150 does not yet accept FP8/BF8 conversion and pack instructions, across plain, DPP, E64, and SDWA spellings. The repeated `instruction not supported on this GPU` diagnostic ties this file directly to subtarget enablement logic; it is the inverse of later gfx1170 positive coverage.
