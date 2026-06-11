# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-typeof.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-typeof.td`
Purpose: tests `GITypeOf` propagation from matched operands into apply-side temp regs and typed constants. `Test0` matches `G_MUL $dst, $src, -1` and emits a typed zero/temp constant plus `G_SUB`. Role: ensures type recording during matching can be reused by later actions. Risk/study note: wrong type propagation here would create malformed Generic MIR.
