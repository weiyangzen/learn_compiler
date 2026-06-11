# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzbs-valid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzbs-valid.s`
Purpose: Positive coverage for single-bit instructions in `Zbs`.
Important symbols/configuration: Requires `+zbs`; covers register and immediate forms of `bclr`, `bset`, `binv`, `bext`.
Dependencies/integration: Standard MC regression for scalar single-bit manipulations.
Risks/study notes: Immediate examples are minimal (`1` only), so this is feature/encoding coverage more than range coverage.
