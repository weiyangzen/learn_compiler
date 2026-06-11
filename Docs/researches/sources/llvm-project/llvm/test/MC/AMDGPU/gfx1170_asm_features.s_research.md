# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_features.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_features.s`
Small targeted feature test for gfx1170 VOPD encoding: dual `mov_b32` uses OpY `SRC2` source-cache when OpX is also `mov_b32`. It depends on `llvm-mc -show-encoding` and serves as a precise regression check for dual-issue operand-cache behavior rather than general parser coverage.
