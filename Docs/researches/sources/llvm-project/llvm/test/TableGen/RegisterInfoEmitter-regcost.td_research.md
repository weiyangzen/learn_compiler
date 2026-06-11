# Research: sources/llvm-project/llvm/test/TableGen/RegisterInfoEmitter-regcost.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/RegisterInfoEmitter-regcost.td`
Purpose: tests single-entry `CostPerUse` emission. Important symbols are `S0`..`S3`, `D0`, `D1`, `SRegs`, `DRegs`; dependency is register-info generation. Integration role: verifies default zero cost, emitted cost table width `1`, and allocatable membership side table. Risk/study note: baseline counterpart to the list/tuple variants.
