# Research: sources/mold/src/arch-sh4.cc

Source group: `group-007378-b0601007302e`
Grouped report: `Docs/researches/groups/group-007378-b0601007302e_research.md`

## `sources/mold/src/arch-sh4.cc`
- Purpose: SuperH-4 backend handling SH4 PLT, relocations, TLS, and SH4’s unusual addend model.
- Important symbols: `get_addend`, `write_addend`, PLT writers, relocation/scan methods.
- Dependencies/config: `E = MOLD_TARGET`; SH4 uses RELA records but effective addends are read from relocated contents, so this file overrides addend read/write behavior; PLT encoding differs for PIC vs non-PIC.
- Integration role: scan phase sets `NEEDS_GOT`, `NEEDS_PLT`, `NEEDS_TLSGD`, `NEEDS_GOTTP`, `needs_tlsld`; apply phase uses GOT-relative calculations and SH4-specific runtime code patterns.
- Risks: `R_SH_DIR32` is largely left for dynamic handling; GNU ifunc is explicitly unsupported and errors out; the file comments note ecosystem/toolchain bit rot and frequent text relocations.
- Study notes: the main architectural quirk for study is not the instruction set but the ABI mismatch: RELA container, REL-style semantics.
