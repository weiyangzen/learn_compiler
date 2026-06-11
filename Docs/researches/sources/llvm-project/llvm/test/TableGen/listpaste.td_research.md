# Research: sources/llvm-project/llvm/test/TableGen/listpaste.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/listpaste.td`
Alternative syntax test where `#` concatenates lists. `A` and `A1` verify that list-paste behaves like `!listconcat`, including empty-list cases and direct list literals. It guards parser/operator overloading for `#`.
