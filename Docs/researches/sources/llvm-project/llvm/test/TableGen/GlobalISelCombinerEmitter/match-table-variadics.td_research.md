# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-variadics.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-variadics.td`
Purpose: validates variadic operand matching and reuse in the combiner DSL. It covers exact-arity rules, `GIVariadic<2,4>` range matching, custom C++ access to remaining operands, and `GIR_CopyRemaining` in apply patterns. Role: ensures variadic operand groups are represented consistently in both matcher predicates and emitted actions. Study note: this is the main reference for variadics in combiner rules.
