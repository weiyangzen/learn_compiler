# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc-reloc.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc-reloc.s`
Simple relocation emission test for PPC ELF function calls. It checks `bl printf@plt` becomes `R_PPC_PLTREL24` and `_GLOBAL_OFFSET_TABLE_@local-4` becomes `R_PPC_LOCAL24PC` with addend `-4`; integration role is validating common call/GOT relocation lowering.
