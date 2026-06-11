# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-cxx.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-cxx.td`
Purpose: validates interaction between MIR patterns and custom C++ match/apply code. The rules cover one/two custom match predicates, pure custom apply sequences, and `combine(...)` shorthand. Role: ensures custom predicates get IDs, custom actions preserve evaluation order, and match-table entries dispatch to the right apply handler. Study note: this file is the main reference for C++ hook lowering.
