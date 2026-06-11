# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzalrsc-valid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzalrsc-valid.s`
Purpose: Positive coverage for LR/SC instructions under either `A` or `Zalrsc`.
Important symbols/configuration: Runs under `+a` and `+zalrsc`; covers `lr.w` and `sc.w` with all AQ/RL suffixes and `-M no-aliases`.
Dependencies/integration: Confirms LLVM models LR/SC as available from full atomic extension or the dedicated LR/SC subset.
Risks/study notes: Another extension-decomposition test. Byte patterns are useful for locating AQ/RL bits in LR/SC encodings.
