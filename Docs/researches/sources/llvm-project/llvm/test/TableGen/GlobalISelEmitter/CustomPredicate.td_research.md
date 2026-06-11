# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/CustomPredicate.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/CustomPredicate.td`
Purpose: exercises predicate enumeration and emitted matcher code for MI PatFrag predicates across commutative and non-commutative shapes, including multi-alternative `PatFrags`. Important symbols are `or_oneuse`, `and_or_pat`, `mul_pat`, `sub3_pat`, `patfrags_test_pat`, and `PredicateCodeUsesOperands`; risks are missing enum cases, broken operand recording under commutation, or dropped predicate checks in generated tables.
