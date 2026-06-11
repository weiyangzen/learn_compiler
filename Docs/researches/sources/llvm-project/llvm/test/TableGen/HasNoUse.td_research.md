# Research: sources/llvm-project/llvm/test/TableGen/HasNoUse.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/HasNoUse.td`
Purpose: validates `HasNoUse` predicates in both SelectionDAG and GlobalISel. Important symbols are `NO_RET_ATOMIC_ADD`, `binary_atomic_op<atomic_load_add>`, and `HasNoUse = true`; dependencies are shared target/common test support. Integration role: checks SDAG emits `hasAnyUseOfValue(0)` filtering and GlobalISel emits `GIM_CheckHasNoUse` before selecting the no-return atomic form. Risk/study note: this is a direct bridge test between legacy and GlobalISel predicate semantics.
