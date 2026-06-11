# Research: sources/llvm-project/llvm/test/TableGen/if-empty-list-arg.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/if-empty-list-arg.td`
Parser/type-check smoke test that `!if` accepts empty lists as either branch. `C<bit cond>` defines `X` and `Y` with one empty-branch each; there are no checks because successful parsing/type resolution is the point. It complements the checked `cond` variant.
