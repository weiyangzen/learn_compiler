# Research: sources/llvm-project/llvm/test/TableGen/SetTheory.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/SetTheory.td`
Exhaustive functional test for the primitive `SetTheory` evaluator used by `-print-sets`. It defines `Set<dag>` plus operator records (`add`, `sub`, `and`, `shl`, `trunc`, `rotl`, `rotr`, `decimate`, `sequence`, `interleave`) and checks ordering, deduplication, flattening, and rotation semantics. Integration role is validating TableGen’s DAG-based set algebra, especially order-sensitive transformations.
