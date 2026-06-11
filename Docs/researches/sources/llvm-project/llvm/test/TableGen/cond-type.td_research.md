# Research: sources/llvm-project/llvm/test/TableGen/cond-type.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/cond-type.td`
Negative version of the previous case. `X` tries to store a `!cond` over `B`/`C` into field type `C`, but the expression’s common type is `A`, so tblgen must reject it. This protects sound type-join behavior.
