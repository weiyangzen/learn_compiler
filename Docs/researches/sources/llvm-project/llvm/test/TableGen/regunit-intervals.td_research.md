# Research: sources/llvm-project/llvm/test/TableGen/regunit-intervals.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/regunit-intervals.td`
Purpose: positive test for regunit interval generation and renumbering under `RegistersAreIntervals = 1`. Important symbols are simple registers `R0..R7`, composites `R0_R1`, `R2_R3`, `R4_R6`, `R5_R7`, and register classes `GPR32`/`GPR64`. Risks/study notes: proves the algorithm may renumber units to restore contiguity and checks the exact emitted interval table.
