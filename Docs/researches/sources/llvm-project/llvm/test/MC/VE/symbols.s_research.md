# Research: sources/llvm-project/llvm/test/MC/VE/symbols.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/symbols.s`
General symbol relocation test for `lea`, `@lo/@hi`, and symbol+constant addends (`var+8`). Dependencies are `R_VE_REFLONG`, `R_VE_LO32`, `R_VE_HI32` emission and addend handling. Role is a baseline symbolic-address materialization check. Risk is low and object-writer focused.
