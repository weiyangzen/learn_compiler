# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc32-R_PPC_DTPREL32-reloc.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc32-R_PPC_DTPREL32-reloc.s`
Checks DWARF/debug-section emission of `@DTPREL` relocation with an added bias (`+32768`) on 32-bit PPC. It expects `R_PPC_DTPREL32` in `.rela.debug_info`, showing that TLS relocation lowering is not limited to code/data sections.
