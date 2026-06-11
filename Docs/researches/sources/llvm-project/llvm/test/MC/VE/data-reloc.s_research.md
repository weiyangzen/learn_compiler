# Research: sources/llvm-project/llvm/test/MC/VE/data-reloc.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/data-reloc.s`
Positive VE data-relocation test for `.4byte` absolute/PC-relative and `.8byte` absolute relocations against `_GLOBAL_OFFSET_TABLE_`, checking emitted `R_VE_REFLONG`, `R_VE_SREL32`, and `R_VE_REFQUAD`. Role is the success-path counterpart to `data-reloc-error.s`. Risk is low and object-writer focused.
