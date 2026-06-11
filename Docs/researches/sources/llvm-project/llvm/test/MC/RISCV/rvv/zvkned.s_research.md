# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvkned.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvkned.s`
Purpose: Positive coverage for vector AES encryption/decryption and key schedule instructions.
Important symbols/configuration: Requires `+zve32x,+zvkned`; covers `vaesdf/ef/dm/em` in `.vv` and `.vs`, `vaeskf1.vi`, `vaeskf2.vi`, and `vaesz.vs`, with edge immediates and `v0` destination samples.
Dependencies/integration: Tests encoding and gating for both round ops and key-schedule ops within `Zvkned`.
Risks/study notes: Immediate ranges for `vaeskf*` are sampled at low and high values. This file is a good map of the extension’s subfamilies.
