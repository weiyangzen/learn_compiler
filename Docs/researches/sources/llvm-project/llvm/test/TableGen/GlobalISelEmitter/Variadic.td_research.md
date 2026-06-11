# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/Variadic.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/Variadic.td`
Purpose: checks that variadic `G_BUILD_VECTOR` patterns still emit explicit operand-count guards even when per-operand access would otherwise be safe. Integration role is matcher correctness under competing pattern complexity (`AddedComplexity = 1000`); risk is a higher-priority one-element rule incorrectly matching multi-element vectors.
