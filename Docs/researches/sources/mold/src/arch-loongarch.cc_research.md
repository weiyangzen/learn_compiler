# Research: sources/mold/src/arch-loongarch.cc

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/src/arch-loongarch.cc`
- Purpose: LoongArch backend covering relocations, PLT, EH-frame relocations, linker relaxation/shrinking, GOT/TLS/TLSDESC handling, and ABI-specific PC-relative address encodings.
- Important symbols: page/hi20/higher helpers, immediate-field writers (`write_k12`, `write_j20`, etc.), `is_relaxable_got_load`, `apply_reloc_*`, `scan_relocations`, `shrink_section`.
- Dependencies/integration: heavily tied to generic relocation-shrinking infrastructure via `RelocDelta`; comments note ABI/compiler quirks such as TLSLD behaving like TLSGD.
- Risks/study notes: this backend is unusually relaxation-heavy; instruction deletion and relocation delta tracking are critical; several paths accept ABI/compiler reality over spec purity, especially around TLS and `R_LARCH_PCALA_LO12`.
