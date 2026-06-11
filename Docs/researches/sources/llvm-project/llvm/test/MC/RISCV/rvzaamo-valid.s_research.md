# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzaamo-valid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzaamo-valid.s`
Purpose: Positive coverage for AMO word instructions under either base `A` or standalone `Zaamo`.
Important symbols/configuration: Runs each test under `+a` and `+zaamo`, with `-M no-aliases`; covers all standard `.w` AMOs and all ordering suffixes `.aq`, `.rl`, `.aqrl`.
Dependencies/integration: Verifies feature factoring in LLVM: AMO arithmetic ops can be enabled by full atomic extension or the AMO subset extension.
Risks/study notes: Useful matrix for AQ/RL bit placement. Because the same instruction set is tested twice under different features, this file documents extension decomposition behavior.
