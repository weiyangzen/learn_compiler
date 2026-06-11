# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvksed.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvksed.s`
Purpose: Positive coverage for SM4 block cipher instructions.
Important symbols/configuration: Requires `+zve32x,+zvksed`; covers `vsm4k.vi` with two immediates and `vsm4r.vv/.vs`.
Dependencies/integration: Tests encoding and gating for both key schedule and round-transform subfamilies.
Risks/study notes: The sampled immediates show upper-end encoding behavior for `vsm4k.vi`.
