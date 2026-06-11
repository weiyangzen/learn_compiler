# Research: sources/llvm-project/llvm/test/TableGen/DAGDefaultOps.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DAGDefaultOps.td`
Purpose: tests `OperandWithDefaultOps` in SelectionDAG pattern emission. Key defs are `OptionalIntOperand` defaulting to `(i32 0)`, instruction family `RRI`, explicit `Pat` rules for `AddRRI`, and pattern-carrying `SubRRI`/`MulRRI`/`MulIRR`. Role: ensures missing operands inject default immediates during matcher generation, both in explicit `Pat` and instruction-embedded `Pattern`. Risk/study note: operand order variation in `MulIRR` shows defaults are positional.
