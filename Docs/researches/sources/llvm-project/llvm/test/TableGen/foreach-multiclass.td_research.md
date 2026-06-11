# Research: sources/llvm-project/llvm/test/TableGen/foreach-multiclass.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/foreach-multiclass.td`
Extensive test of `foreach` inside multiclasses and `defm`. It covers empty/non-empty lists, loop-derived names, inherited multiclasses, nested loops, conditional loop-driven emission, and using loop-sourced records as multiclass args. Study note: this is the most complete reference for how `foreach` interacts with `defm`.
