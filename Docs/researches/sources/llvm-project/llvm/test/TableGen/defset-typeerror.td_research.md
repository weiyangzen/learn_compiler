# Research: sources/llvm-project/llvm/test/TableGen/defset-typeerror.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/defset-typeerror.td`
Negative type-check for `defset`. `defset list<B> Bs` contains `A0 : A<1>`, which must be rejected as an incompatible record type. This protects typed record-collection semantics.
