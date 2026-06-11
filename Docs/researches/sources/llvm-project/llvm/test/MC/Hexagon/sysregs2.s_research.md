# Research: sources/llvm-project/llvm/test/MC/Hexagon/sysregs2.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/sysregs2.s`
Object/disassembly test for system-register read/write syntax, including many named aliases introduced by bug fixes. Important coverage includes both pair transfers (`sgp1:0`, `badva1:0`) and single names like `stid`, `elr`, `pmucnt*`, `s70`-`s80`; it integrates as parser+printer alias canonicalization coverage. Risk is large alias surface and historical bug-regression focus.
