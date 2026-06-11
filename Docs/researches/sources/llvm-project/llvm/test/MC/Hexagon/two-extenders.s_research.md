# Research: sources/llvm-project/llvm/test/MC/Hexagon/two-extenders.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/two-extenders.s`
Regression test for packets needing two extenders and for GP-relative vs absolute extended memory syntax. Important cases show both instructions in a packet receiving separate `immext`s, plus a large catalog contrasting non-extended `gp+#0x1000` with extended `##0x1000` loads/stores; it integrates at the relaxation/packetizer boundary. Risk is heavy output brittleness; study the first two packetized cases, then the GP-vs-absolute normalization table.
