# Research: sources/llvm-project/llvm/test/MC/Mips/relocation-n64.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/relocation-n64.s`
Focused N64 relocation test for composite relocations generated from `%hi/%lo(%neg(%gp_rel(...)))`, including microMIPS variants and a PC-relative `.quad` expression. Important symbols are `foo` in `.text` and `bar` in `.data`; the key study note is that N64 emits relocation triplets such as `R_MIPS_GPREL16/R_MIPS_SUB/R_MIPS_HI16`, so backend bugs here are usually composition/order bugs rather than encoding bugs.
