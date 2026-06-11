# Research: sources/llvm-project/llvm/test/TableGen/if-type.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/if-type.td`
Negative subtype-join test for `!if`. Choosing between `B` and `C` and storing into `C` must fail because the expression type collapses to `A`. It mirrors `cond-type.td` for the binary conditional operator.
