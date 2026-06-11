# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/immarg-predicated.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/immarg-predicated.td`
Purpose: tests predicated immarg matching with `TImmLeaf`, producing both `GIM_CheckIsImm` and `GIM_CheckImmOperandPredicate`. Integration role is specialized intrinsic-imm validation; risk is treating `timm` like a generic constant and bypassing the operand predicate.
