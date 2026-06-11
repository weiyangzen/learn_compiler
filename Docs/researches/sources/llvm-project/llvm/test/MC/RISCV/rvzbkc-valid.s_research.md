# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzbkc-valid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzbkc-valid.s`
Purpose: Positive coverage for crypto carryless multiply subset `Zbkc`.
Important symbols/configuration: Requires `+zbkc`, and also retests under `+zbkc,+zbc`; covers `clmul` and `clmulh`.
Dependencies/integration: Verifies instructions are accepted from the subset alone or alongside the broader `Zbc`.
Risks/study notes: This is primarily a feature-predicate decomposition test rather than an opcode-surface test.
