# Research: sources/llvm-project/llvm/test/TableGen/dag-isel-res-order.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/dag-isel-res-order.td`
Result-order test for multi-result DAG patterns. `INSTR` matches `udivrem` and ensures `Results = #2 #3` and `OPC_CompleteMatch` preserve the record’s operand order (`r1`, `r0`) versus DAG result order. This matters for correct multi-def instruction selection.
