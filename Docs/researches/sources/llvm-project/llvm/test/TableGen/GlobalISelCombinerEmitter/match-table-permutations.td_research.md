# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-permutations.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-permutations.td`
Purpose: large stress test for permutation expansion when multiple patfrags each have multiple alternatives and C++ predicates refer to bound operands. `MatchFooPerms` alternatives across `a`, `b`, and `c` produce many generated C++ predicate IDs and matcher branches. Role: validates deterministic permutation enumeration, correct operand remapping per alternative, and safe folding checks. Risk/study note: compile-time explosion is the main risk; this file documents the emitted shape.
