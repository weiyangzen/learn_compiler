# Research: sources/llvm-project/llvm/test/MC/Hexagon/z-instructions.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/z-instructions.s`
Tests v66 `z` register/vector load syntax, including coexistence with quad `vrmpyz` and `v13.tmp` in one packet. Important forms are `z = vmem(...)` with post-increment, base+offset, and `m0`, integrating as parser/disassembler support for the new `z` destination. Risk is that `z` is a special name with packet interactions; this file captures the basic accepted combinations.
