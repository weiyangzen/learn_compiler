# Research: sources/llvm-project/llvm/test/TableGen/foreach-range-parse-errors1.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/foreach-range-parse-errors1.td`
Negative test for ranges starting at a negative value. `foreach Index = -1 - 0` must be rejected as an invalid negative range. It enforces current range grammar restrictions.
