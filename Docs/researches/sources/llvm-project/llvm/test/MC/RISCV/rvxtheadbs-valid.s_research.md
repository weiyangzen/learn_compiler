# Research: sources/llvm-project/llvm/test/MC/RISCV/rvxtheadbs-valid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvxtheadbs-valid.s`
Purpose: Positive coverage for T-Head bit-test instruction `th.tst`.
Important symbols/configuration: Requires `+xtheadbs`; tests immediates `1` and `31` on both `riscv32` and `riscv64`.
Dependencies/integration: Validates vendor extension feature gating, encoding, and objdump rendering.
Risks/study notes: Simple vendor-extension smoke test; immediate range edges are partially sampled.
