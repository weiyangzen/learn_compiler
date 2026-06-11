# Research: sources/llvm-project/llvm/test/MC/Hexagon/ro-c9.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/ro-c9.s`
Minimal negative packet test proving writes to read-only `pc` are rejected. It overlaps conceptually with `registers_readonly.s` but focuses on packet syntax. Risk is low; it is a narrow regression pin.
