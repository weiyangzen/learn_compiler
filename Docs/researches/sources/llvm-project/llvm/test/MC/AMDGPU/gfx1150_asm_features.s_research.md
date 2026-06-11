# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1150_asm_features.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1150_asm_features.s`
Real-true16 companion to the previous file, preserving the same subtarget feature claim but expressing half operands with `.h/.l`. It is useful for comparing whether the new SGPR/inlinable-constant DPP allowance is orthogonal to true16 parsing, with encoding checks serving as the ABI-relevant contract.
