# Research: sources/llvm-project/llvm/test/MC/Hexagon/missing_label.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/missing_label.s`
Confirms local labels beginning with `.I1` survive object emission and disassembly. The test is minimal: `nop` under `.I1:` plus label-presence checks, integrating as a symbol/debug-printing regression. Risk is low; it mainly guards against label omission in objdump output.
