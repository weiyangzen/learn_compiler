# Research: sources/llvm-project/llvm/test/MC/LoongArch/Macros/aliases-br.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Macros/aliases-br.s`
Macro/alias test showing branch aliases canonicalize to base instructions, e.g. `bgt` -> `blt` with operands swapped. It also covers zero-comparison aliases like `bltz/bgtz/blez/bgez`; integration role is assembler alias lowering. Risk is low, but operand swapping is the key study point.
