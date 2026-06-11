# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11-promotions.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11-promotions.s`
Same promotion study as the previous file but under `+real-true16`, so half-precision operands use `.l/.h` and true16 register-lane syntax becomes part of the contract. It is a high-signal reference for how gfx11 promotion interacts with real true16 parsing, DPP, VOP3/VOP3P escalation, and implicit/explicit suffix normalization.
