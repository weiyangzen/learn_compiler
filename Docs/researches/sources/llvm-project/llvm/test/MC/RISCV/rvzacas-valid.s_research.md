# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzacas-valid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzacas-valid.s`
Purpose: Positive coverage for word/doubleword compare-and-swap under `Zacas`.
Important symbols/configuration: Uses `+a,+zacas`; tests `amocas.w` and `amocas.d`, optional explicit zero offset, zero-register cases, and AQ/RL suffixes.
Dependencies/integration: Similar structure to `rvzabha-zacas-valid.s` but for base widths.
Risks/study notes: Confirms `Zacas` stands alone for W/D forms, while B/H forms need `Zabha` in addition.
