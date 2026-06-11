# Research: sources/llvm-project/llvm/test/TableGen/dag-isel-instrument.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/dag-isel-instrument.td`
`-instrument-coverage` test for DAG isel. `INSTR` matching `udivrem` must emit `OPC_Coverage` after node emission, and helper tables must map coverage indices back to pattern/include strings. Integration role is selector coverage tooling.
