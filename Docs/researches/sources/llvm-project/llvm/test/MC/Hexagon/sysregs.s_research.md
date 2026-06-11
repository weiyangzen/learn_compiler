# Research: sources/llvm-project/llvm/test/MC/Hexagon/sysregs.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/sysregs.s`
Assembler printer test for many system register names and aliases, mostly pair moves like `r1:0 = s75:74` and the alias `pcycle`. It depends on register-name tables and integrates as textual alias coverage for special registers. Risk is long repetitive data that is easy to desync from the target register map; study by alias families rather than every line.
