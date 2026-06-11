# Research: sources/llvm-project/llvm/test/MC/Hexagon/v62a_regs.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/v62a_regs.s`
Checks that v62-added control/system registers such as `framelimit`, `framekey`, `pktcount*`, and `utimer*` are accepted only on v62. It uses both positive v62 disassembly checks and negative v60 diagnostics, integrating as version-gated register-name coverage. Risk is version skew; study the positive/negative matrix.
