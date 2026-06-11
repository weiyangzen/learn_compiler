# Research: sources/mold/src/arch-m68k.cc

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/src/arch-m68k.cc`
- Purpose: m68k backend implementing relocations, PLT generation, GOT/TLS relocations, and `.eh_frame` relocation handling.
- Important symbols: `write_plt_header/entry`, `apply_reloc_alloc/nonalloc`, `scan_relocations`, size-checked write helpers for 8/16/32-bit relocations.
- Dependencies/integration: simpler than newer backends; uses generic linker abstractions and big-endian integer wrappers (`ub16`, `ub32`).
- Risks/study notes: backend explicitly rejects GNU `ifunc` on m68k; otherwise logic is relatively direct, making it a good contrast point when studying more complex TLS and relaxation-heavy targets.
