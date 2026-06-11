# Research: sources/mold/src/arch-ppc64v2.cc

Source group: `group-007378-b0601007302e`
Grouped report: `Docs/researches/groups/group-007378-b0601007302e_research.md`

## `sources/mold/src/arch-ppc64v2.cc`
- Purpose: PowerPC64 ELFv2 backend for modern `ppc64le`, with support for both classic TOC-based PIC and Power10 PC-relative forms.
- Important symbols: `write34`, `get_local_entry_offset`, relocation/scan/thunk methods, `PPC64SaveRestoreSection::copy_buf`, `ppc64_save_restore_insns`, and `get_eflags`.
- Dependencies/config: `E = PPC64V2`; depends on `ctx.extra.TOC`, `ctx.extra.is_power10`, symbol metadata `esym().ppc64_local_entry`, `ppc64_preserves_r2()`, `ppc64_uses_toc()`, and Power10 `_NOTOC` relocations.
- Integration role: chooses between direct branches, PLT/r2-saving thunks, or Power10 PC-relative thunks; synthesizes missing GCC save/restore helper routines into a dedicated section; reports ELF flags via `get_eflags() = 2`.
- Risks: mixed TOC/non-TOC calling is delicate; scan phase globally flips `ctx.extra.is_power10` when `_NOTOC` relocations appear, which changes thunk encoding; branch call sites may have their trailing NOP rewritten to restore `r2`.
- Study notes: ELFv2 removes `.opd`, but local-entry handling and TOC preservation still make PPC64 more stateful than most backends.
