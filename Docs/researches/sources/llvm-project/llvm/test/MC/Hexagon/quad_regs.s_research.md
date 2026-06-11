# Research: sources/llvm-project/llvm/test/MC/Hexagon/quad_regs.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/quad_regs.s`
Parser/disassembler test for Hexagon v66 HVX quad register syntax. The single instruction `v3:0.w = vrmpyz(v0.b,r0.b)` verifies quad-register parsing/printing under `-mhvx`; it integrates as ISA syntax enablement coverage. Risk is low but important because quad register syntax is easy to break in the parser.
