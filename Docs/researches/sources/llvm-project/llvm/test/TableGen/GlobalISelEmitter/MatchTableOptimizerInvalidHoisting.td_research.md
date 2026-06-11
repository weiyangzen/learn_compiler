# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/MatchTableOptimizerInvalidHoisting.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/MatchTableOptimizerInvalidHoisting.td`
Purpose: regression that forbids hoisting a `GIM_CheckCxxInsnPredicate` out of branches when the predicate depends on recorded operands that differ per PatFrag alternative. Important symbols are `ThreeOpFrag`, `ptradd_commutative`, and `PredicateCodeUsesOperands`; risk is optimizer deduplicating structurally similar branches while changing predicate inputs.
