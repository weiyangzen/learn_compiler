# Research: sources/llvm-project/llvm/test/TableGen/CompressInstEmitter/suboperands.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/CompressInstEmitter/suboperands.td`
Purpose: exercises `CompressPat` handling when operands are composite (`MIOperandInfo`) and when source/destination shapes differ between compressed and uncompressed forms. Important defs are `MemOpnd`/`MemOpndC`, immediates `simm6`/`simm12`, and three `BigInst`/`SmallInst` pairs. Role: validates operand validation helpers plus correct operand flattening/repacking in compress, uncompress, and machine-level compressibility checks. Risk/study note: suboperand ordering is the central hazard.
