# Research: sources/llvm-project/llvm/test/MC/Hexagon/two_ext.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/two_ext.s`
Checks relaxation can generate two extenders in a packet with two calls. The packet has predicated calls to `foo_a` and `foo_b`, and expected disassembly shows two `immext(#0)` lines; integration role is packet relaxation correctness. Risk is layout/relaxation sensitivity.
