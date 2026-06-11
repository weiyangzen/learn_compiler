# Research: sources/mold/src/arch-arm64.cc

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/src/arch-arm64.cc`
- Purpose: ARM64 backend implementing relocations, PLT/thunks, `.eh_frame` relocations, GOT/TLS relaxations, and thunk size shrinking for short/long branch stubs.
- Important symbols: `write_adrp`, `write_adr`, `write_movn_movz`, `InputSection::apply_reloc_alloc/nonalloc/scan_relocations`, `Thunk::shrink_size/copy_buf`, `write_plt_*`.
- Dependencies/integration: uses generic linker scaffolding and ARM64 relocation semantics; relies on page-based address calculations and optional relaxation when `ctx.arg.relax` is enabled.
- Risks/study notes: many optimizations rewrite instruction pairs in place (`ADRP+ADD` to `ADR`, GOT load to immediate address calc, TLSDESC relaxations); correctness depends on validating neighboring relocations and matching register usage.
