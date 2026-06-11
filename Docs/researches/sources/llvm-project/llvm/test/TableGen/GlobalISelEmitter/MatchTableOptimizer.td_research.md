# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/MatchTableOptimizer.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/MatchTableOptimizer.td`
Purpose: targeted optimizer test for prefix hoisting, specifically whether `GIM_CheckPointerToAny` is merged only when input/output sizes and regclasses are compatible. `LOAD8/LOAD32` must stay split while `LOAD16/LOAD16Imm` can share a header; risk is invalid hoisting that changes matcher meaning or prevents later fold-specific checks.
