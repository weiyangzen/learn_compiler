# Research: sources/llvm-project/llvm/test/TableGen/let-append-bitrange-error.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/let-append-bitrange-error.td`
Negative test for `let append` on bitranges. `flags{0-3}` must be rejected because append/prepend only apply to whole fields of appendable types. It protects the new syntax from ambiguous partial-field semantics.
