# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzbc-valid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzbc-valid.s`
Purpose: Positive coverage for scalar carryless multiply instructions.
Important symbols/configuration: Requires `+zbc`; tests `clmul`, `clmulr`, `clmulh`.
Dependencies/integration: Straightforward feature-gate/encoding coverage.
Risks/study notes: Small file, mainly a scalar analog to vector carryless multiply tests.
