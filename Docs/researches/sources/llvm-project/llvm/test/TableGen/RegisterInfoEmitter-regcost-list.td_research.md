# Research: sources/llvm-project/llvm/test/TableGen/RegisterInfoEmitter-regcost-list.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/RegisterInfoEmitter-regcost-list.td`
Purpose: tests multi-entry `CostPerUse` emission for plain registers. Important symbols are `S0`..`S3` with two-element cost lists and classes `SRegs`, `DRegs`; dependency is register-info generation. Integration role: checks flattened cost tables, allocatable-class membership table, and recorded per-register descriptor width `2`. Risk/study note: shows how multi-dimensional cost metadata is serialized.
