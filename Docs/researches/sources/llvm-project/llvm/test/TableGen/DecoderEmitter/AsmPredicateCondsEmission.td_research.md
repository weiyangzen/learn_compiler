# Research: sources/llvm-project/llvm/test/TableGen/DecoderEmitter/AsmPredicateCondsEmission.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/AsmPredicateCondsEmission.td`
Purpose: regression for decoder emission when a plain `Predicate` and an `AssemblerPredicate` coexist. The key case is `foo` with `Predicates = [Pred1, Pred2]`, where only `Pred2` has an assembler condition. Role: ensures the disassembler emits a valid condition instead of malformed code like `( && Cond2)`. Study note: only assembler predicates should contribute to decode gating.
