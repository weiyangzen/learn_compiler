# Research: sources/llvm-project/llvm/test/TableGen/Slice.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/Slice.td`
Regression test for list slicing/indexing inside multiclasses and `!if`/`!tail` logic. `scalar`, `vscalar`, and combined `myscalar` consume `patterns[0]`/`patterns[1]` to build `NOT` variants, verifying that pattern selection survives template composition. Dependencies are local pseudo target constructs; risk is incorrect list indexing in multiclass-instantiated instruction patterns.
