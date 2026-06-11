# Research: sources/llvm-project/llvm/test/TableGen/RegisterInfoEmitter-regcost-tuple.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/RegisterInfoEmitter-regcost-tuple.td`
Purpose: tests `CostPerUse` propagation through register tuples. Important symbols are `S0`..`S15`, subreg indices `sub0`..`sub3`, tuple defs `GPR64`, `GPR128`, and classes `GPR_64`, `GPR_128`; dependency is register-info generation. Integration role: verifies tuple registers inherit cost vectors derived from their constituent registers and that flattened tables contain both cost dimensions. Risk/study note: relevant for allocators that use tuple-register costs.
