# Research: sources/llvm-project/llvm/test/TableGen/RegisterInfoEmitter-BaseClassOrder.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/RegisterInfoEmitter-BaseClassOrder.td`
Purpose: tests base-register-class selection order for overlapping classes. Important symbols are `BaseA`, `BaseB`, `BaseC`, `BaseClassOrder`, and registers `R0`..`R6`; dependency is register-info generation. Integration role: verifies physical-register-to-base-class mapping prefers lower `BaseClassOrder`, then definition order on ties. Risk/study note: impacts debug/info queries that expect a canonical base class.
