# Research: sources/llvm-project/llvm/test/MC/ARM/mve-vmov-pair.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/mve-vmov-pair.s`
Purpose: tests pairwise `vmov` transfers between two core registers and two fixed lanes of one `Q` register, in both directions. Dependencies/integration: it mostly validates semantic matcher rules rather than feature gates, specifically “same Q register” and required lane-pair shapes `(2,0)` or `(3,1)`; this is a good file to consult when implementing compound lane-move operand checks.
