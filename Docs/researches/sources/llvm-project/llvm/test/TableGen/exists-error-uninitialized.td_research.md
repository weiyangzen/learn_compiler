# Research: sources/llvm-project/llvm/test/TableGen/exists-error-uninitialized.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/exists-error-uninitialized.td`
Negative `!exists` test for `?`. Uninitialized values are not acceptable name arguments, and tblgen must diagnose the bad argument type. It covers another crash-prone edge.
