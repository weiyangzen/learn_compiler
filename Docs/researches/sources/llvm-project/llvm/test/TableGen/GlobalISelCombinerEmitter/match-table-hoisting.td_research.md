# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-hoisting.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-hoisting.td`
Purpose: regression that shared predicates using `GIM_CheckIsSameOperandIgnoreCopies` are not incorrectly hoisted out of leaf rule matchers. `SharedPreds0` and `SharedPreds1` look similar but depend on different recorded instructions. Role: prevents runtime crashes from referencing “other MI” state before it exists. Study note: the emitted table intentionally duplicates the predicate in each rule branch.
