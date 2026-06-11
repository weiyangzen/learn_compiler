# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-imms.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-imms.td`
Purpose: checks immediate handling in combiner matching and emission. It distinguishes raw immediates, implicit `G_CONSTANT` building, and typed constant-immediate (`CImm`) emission. Role: verifies `GIM_CheckConstantInt8`, `GIM_CheckLiteralInt`, `GIR_AddImm8`, `GIR_BuildConstant`, and `GIR_AddCImm` selection. Risk/study note: constant-like things are represented differently depending on opcode and context.
