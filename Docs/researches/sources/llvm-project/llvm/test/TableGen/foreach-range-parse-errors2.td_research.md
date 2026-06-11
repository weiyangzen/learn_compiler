# Research: sources/llvm-project/llvm/test/TableGen/foreach-range-parse-errors2.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/foreach-range-parse-errors2.td`
Negative range test using a record field that resolves negative. `Constants.NegOne` feeding the upper bound must still trigger `invalid range, cannot be negative`. This ensures semantic checking happens after field resolution.
