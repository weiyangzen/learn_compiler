# Research: sources/llvm-project/llvm/test/TableGen/cast-list-initializer.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/cast-list-initializer.td`
Small test that `!cast<int>` works inside list literals. `Foo<bits<8>>` converts a bitvector and another inline bits literal into `list<int>` fields, checking constant conversion in aggregate initializers. It guards expression typing inside list construction.
