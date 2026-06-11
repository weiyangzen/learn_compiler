# Research: sources/llvm-project/llvm/test/TableGen/dag-isel-complexpattern.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/dag-isel-complexpattern.td`
SelectionDAG matcher-generation test for typed `ComplexPattern` use. `CP32` plus `INSTR` verify that `(CP32)` contributes an `i32` type check before complex-pattern selection in an otherwise ambiguous integer context. It guards a real selector ambiguity class.
