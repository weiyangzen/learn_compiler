# Research: sources/llvm-project/llvm/test/TableGen/foreach-range-parse-errors3.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/foreach-range-parse-errors3.td`
Negative parser test for non-integer range bounds. `"0" - 1` must fail as “expected integer or bitrange”. It guards type checking in range syntax.
