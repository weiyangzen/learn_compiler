# Research: sources/llvm-project/llvm/test/TableGen/compare.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/compare.td`
Broad semantics test for comparison bang operators. It checks `!eq`/`!ne`/ordering across `bit`, `bits`, `int`, `string`, and records, plus error cases for unsupported operand kinds. This is foundational constant-folding/type-check coverage.
