# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc32-reloc-directive.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc32-reloc-directive.s`
PowerPC analogue of the MIPS `.reloc` tests: it checks printing and emitted relocations for `R_PPC_NONE`, `R_PPC_ADDR32`, `R_PPC_REL16_HI`, `R_PPC_REL16_HA`, and BFD aliases. Important study point is that integer addends print as `- 0x...` targets in readobj output, while symbol-based relocations retain symbol/addend separation.
