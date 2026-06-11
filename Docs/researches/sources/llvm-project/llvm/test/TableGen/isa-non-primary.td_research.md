# Research: sources/llvm-project/llvm/test/TableGen/isa-non-primary.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/isa-non-primary.td`
`!isa` test across non-primary base classes. `D` inherits from `B` and `C`, and `Op<E1>` must see that `E1` is-a `C` while `E2` is not. It validates subtype checks over multiple inheritance, not just the first parent.
