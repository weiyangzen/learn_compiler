# Research: sources/llvm-project/llvm/test/MC/VE/sym-got.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/sym-got.s`
Tests GOT-based address materialization using `@pc_lo/@pc_hi` for `_GLOBAL_OFFSET_TABLE_` and `@got_lo/@got_hi` for `dst`, plus the expected relocation types `R_VE_PC_LO32`, `R_VE_PC_HI32`, `R_VE_GOT_LO32`, `R_VE_GOT_HI32`. Role is critical VE PIC/GOT relocation coverage. Study note: `sic` + `lea.sl` sequence is the canonical VE pattern for multi-part address formation.
