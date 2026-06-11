# Research: sources/llvm-project/llvm/test/TableGen/arithmetic.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/arithmetic.td`
Functional test for arithmetic/bitwise bang operators on `bits`. Class `A` computes `!add`, `!sub`, `!and`, `!or`, `!xor`, shifts, and signed shift-right across differing widths, while `A1` checks negative-int `!sra`. It serves as a compact semantic baseline for numeric constant folding.
