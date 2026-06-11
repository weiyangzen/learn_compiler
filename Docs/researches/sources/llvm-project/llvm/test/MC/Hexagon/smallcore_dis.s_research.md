# Research: sources/llvm-project/llvm/test/MC/Hexagon/smallcore_dis.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/smallcore_dis.s`
Disassembly-format test for `hexagonv67t` small-core packets. The file checks that memory operands disassemble with explicit `+#0` and packet braces/indentation remain stable; it integrates as arch-specific objdump output coverage. Risk is output-format sensitivity.
