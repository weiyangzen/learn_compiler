# Research: sources/llvm-project/llvm/test/MC/VE/sym-lea.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/sym-lea.s`
Simple symbolic `lea` test for absolute symbol and symbol-minus-current-location expression, expecting `R_VE_REFLONG` and `R_VE_SREL32`. Role is the minimal relocation smoke test for VE `lea`. Study note: the local label in printed assembly proves the assembler rewrites `tgt2-.` into label-relative form.
