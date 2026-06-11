# Research: sources/llvm-project/llvm/test/TableGen/listsplat.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/listsplat.td`
Functional and negative test for `!listsplat`. `X` and `Y` generate repeated int/string lists for counts `0..2`, while `ERROR1` rejects negative counts. This operator is also used indirectly in intrinsic tests, so its semantics matter broadly.
