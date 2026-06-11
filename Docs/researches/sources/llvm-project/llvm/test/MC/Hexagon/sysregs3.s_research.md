# Research: sources/llvm-project/llvm/test/MC/Hexagon/sysregs3.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/sysregs3.s`
Verifies exceptions to normal grouping rules for certain system registers such as `ssr` and `ccr:ssr`. The important role is packet grouping legality rather than opcode encoding, checked by ensuring mixed packets with memory ops still print correctly. Risk is that the underlying rule is implicit; study alongside the comment about grouping exceptions.
