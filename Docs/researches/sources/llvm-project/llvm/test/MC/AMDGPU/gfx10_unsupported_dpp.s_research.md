# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_unsupported_dpp.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_unsupported_dpp.s`
Negative MC test for `gfx1010/gfx1013` that proves many VOP/VOPC/VOPCX instructions reject the `_dpp` form under both `+wavefrontsize32` and `+wavefrontsize64`. Key surface area is DPP syntax (`dpp8`, `quad_perm`, `row_*`, `bank_mask`, `fi`) plus the shared `FileCheck` error `dpp variant of this instruction is not supported`; it integrates as a broad assembler-regression fence, but its long enumerative style is brittle if opcode support changes or error wording shifts.
