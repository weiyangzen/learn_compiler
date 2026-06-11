# Research: sources/llvm-project/llvm/test/TableGen/cond-empty-list-arg.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/cond-empty-list-arg.td`
`!cond` test with empty list values. `C<bit cond>` switches between populated and empty `list<int>` values for `X` and `Y`, proving empty lists preserve type information and resolve correctly. It complements `if-empty-list-arg.td`.
