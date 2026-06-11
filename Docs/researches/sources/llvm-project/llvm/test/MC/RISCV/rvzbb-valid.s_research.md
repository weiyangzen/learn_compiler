# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzbb-valid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzbb-valid.s`
Purpose: Positive coverage for scalar `Zbb` bit-manipulation instructions.
Important symbols/configuration: Requires `+zbb`; covers count operations, sign-extend ops, min/max families, logical negate variants, rotates, rotate-immediate, and `orc.b`.
Dependencies/integration: Broad scalar MC regression for a core bitmanip subset.
Risks/study notes: Includes `rori` boundary examples `31` and `0`, helpful for immediate encoding study.
