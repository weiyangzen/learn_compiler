# Research: sources/llvm-project/llvm/test/TableGen/foreach-range-parse-errors5.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/foreach-range-parse-errors5.td`
Negative parser test for bit-literal range bounds. `0b110 - 0b111` is not accepted as an integer range and must error. It locks down the accepted bound forms.
