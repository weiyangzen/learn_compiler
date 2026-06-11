# Research: sources/mold/src/arch-arm32.cc

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/src/arch-arm32.cc`
- Purpose: ARM32 backend covering relocation decoding/encoding, PLT/thunk generation, `.eh_frame` handling, `.ARM.exidx` synthesis, TLS relaxations, and BE8 instruction byte swapping.
- Important symbols: `get_addend`, `write_addend`, `write_plt_header/entry`, `InputSection::apply_reloc_alloc/nonalloc/scan_relocations`, `Thunk::copy_buf`, `Arm32ExidxSection`, `arm32be_swap_bytes`.
- Dependencies/integration: specialized through `using E = MOLD_TARGET`; deeply depends on generic linker abstractions (`Context`, `Symbol`, `InputSection`, `Thunk`) and ARM relocation enums/instruction encodings.
- Risks/study notes: ARM/Thumb interworking and thunk selection dominate complexity; TLSDESC relaxation rewrites live instruction sequences; big-endian support is BE8-only and relies on mapping symbols `$a/$t/$d` to distinguish code/data correctly.
