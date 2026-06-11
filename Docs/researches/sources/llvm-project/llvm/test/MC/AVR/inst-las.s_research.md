# Research: sources/llvm-project/llvm/test/MC/AVR/inst-las.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-las.s`
Parallel to `inst-lac.s`, but for `las Z, rN`. It confirms the distinct opcode nibble while reusing the same RMW feature path; good study note is that these tests isolate opcode differentiation among similar Z/Rd instructions.
