# Research: sources/mold/src/arch-i386.cc

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/src/arch-i386.cc`
- Purpose: i386 backend handling relocations, PIC vs non-PIC PLT generation, GOT/GOT32X relaxations, TLS GD/LD/TLSDESC relaxations, and `.eh_frame` handling.
- Important symbols: `get_addend`, `write_addend`, `write_plt_header/entry`, helpers `relax_got32x`, `relax_gd_to_le`, `relax_ld_to_le`, `relax_tlsdesc_to_ie/le`, plus `apply_reloc_*` and `scan_relocations`.
- Dependencies/integration: uses generic linker core plus x86-specific relocation/instruction encodings; PLT shape depends on `ctx.arg.pic`.
- Risks/study notes: several relocations require inspecting or rewriting surrounding instruction bytes, so backend correctness depends on compiler-emitted instruction patterns; static linking forces some TLS relaxations because libc may not provide `__tls_get_addr`.
