# Research: sources/llvm-project/llvm/test/TableGen/AsmPredicateCombining.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/AsmPredicateCombining.td`
Purpose: verifies `AssemblerPredicate` boolean composition across disassembler, asm matcher, and asm writer backends. Key defs are `AsmPred1..4` using `all_of`, `any_of`, and `not`, plus `InstAlias` cases that force alias-condition emission. Integration role: proves the same predicate AST is lowered consistently into feature-bit tests and alias condition arrays. Risk/study note: precedence and grouping are the core hazard; the `CHECK`s show the required parenthesization.
