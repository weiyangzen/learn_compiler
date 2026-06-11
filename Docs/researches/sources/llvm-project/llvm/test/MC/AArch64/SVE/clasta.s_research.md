# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/clasta.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/clasta.s`
Positive encoding test for `clasta` across `w/x`, `b/h/s/d`, and `z` destinations, all using predicate `p7` and source `z31.*`. The file’s breadth makes it a compact opcode map for “last active” extraction across the three destination register classes, plus one legal movprfx vector case.
