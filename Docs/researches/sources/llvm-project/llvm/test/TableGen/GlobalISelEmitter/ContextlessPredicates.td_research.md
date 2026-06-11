# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/ContextlessPredicates.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/ContextlessPredicates.td`
Purpose: verifies a PatFrag with `GISelPredicateCode` but no recorded-operand dependence emits `GIM_CheckCxxInsnPredicate` correctly in both optimized and non-optimized match tables. Important symbols are `test_atomic_op_frag`, `IsAtomic`, and `MemoryVT`; risk is optimizer reordering/compacting checks in a way that loses the predicate or its atomic memory preconditions.
