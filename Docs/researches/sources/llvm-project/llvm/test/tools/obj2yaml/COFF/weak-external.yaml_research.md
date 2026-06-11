# Research: sources/llvm-project/llvm/test/tools/obj2yaml/COFF/weak-external.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/COFF/weak-external.yaml`
Purpose: verifies weak external auxiliary records survive COFF round-trip and preserve `Characteristics: 0`. Key pieces are symbol `___main`, its relocation in `.text`, and the `WeakExternal` block (`TagIndex`, `Characteristics`); risk is accidental default-elision or misclassification of weak externals as ordinary externals.
