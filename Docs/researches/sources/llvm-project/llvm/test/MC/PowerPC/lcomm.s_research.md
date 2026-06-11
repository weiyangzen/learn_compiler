# Research: sources/llvm-project/llvm/test/MC/PowerPC/lcomm.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/lcomm.s`
Object layout test for `.lcomm foo, 16, 16` on PPC ELF. It checks `.bss` section type/flags/size/alignment, so the file is about assembler data directive lowering into ELF common storage.
