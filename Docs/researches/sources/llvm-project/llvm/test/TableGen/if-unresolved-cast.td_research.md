# Research: sources/llvm-project/llvm/test/TableGen/if-unresolved-cast.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/if-unresolved-cast.td`
Negative control-flow test for an unresolved cast inside `if`. `!cast<A>("").x` should report an undefined record reference instead of crashing during condition evaluation. It covers error propagation through `if`.
