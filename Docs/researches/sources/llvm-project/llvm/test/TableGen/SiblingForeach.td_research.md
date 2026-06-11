# Research: sources/llvm-project/llvm/test/TableGen/SiblingForeach.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/SiblingForeach.td`
Parser/evaluator test for sibling and nested `foreach` scopes in record generation. `Set<int i,j,k>` plus nested loops generate many defs whose resolved fields prove iterator capture and sibling ordering are correct. It primarily guards scope leakage and name-substitution bugs in top-level foreach expansion.
