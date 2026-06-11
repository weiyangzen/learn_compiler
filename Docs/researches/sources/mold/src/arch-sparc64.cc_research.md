# Research: sources/mold/src/arch-sparc64.cc

Source group: `group-007378-b0601007302e`
Grouped report: `Docs/researches/groups/group-007378-b0601007302e_research.md`

## `sources/mold/src/arch-sparc64.cc`
- Purpose: SPARC64 backend implementing relocations, writable/self-modifying PLT conventions, TLS relaxation, and `.eh_frame` relocations.
- Important symbols: PLT writers, reverse-order `apply_reloc_alloc`, TLS rewrite cases like `R_SPARC_TLS_GD_CALL`, and `scan_relocations`.
- Dependencies/config: `E = SPARC64`; depends on delay-slot semantics, `ctx.extra.tls_get_addr`, GOT/GOTPLT/TLS address helpers, and SPARC-specific relocation fields like `r_type_data`.
- Integration role: scan phase determines GOT/PLT/TLS requirements and may mark `__tls_get_addr` as needing PLT; apply phase can rewrite whole instruction sequences to relax GD/LDM/IE/LE TLS models.
- Risks: reverse iteration is intentional so delay-slot swapping works; TLS relaxations mutate both branch and adjacent instructions, so ordering assumptions are strong; this backend forbids the generic “write addends into relocated places” behavior elsewhere.
- Study notes: SPARC is the clearest delay-slot-sensitive backend in this set, and its PLT is unusual because the runtime mutates executable instructions directly.
