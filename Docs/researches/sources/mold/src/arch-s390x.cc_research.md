# Research: sources/mold/src/arch-s390x.cc

Source group: `group-007378-b0601007302e`
Grouped report: `Docs/researches/groups/group-007378-b0601007302e_research.md`

## `sources/mold/src/arch-s390x.cc`
- Purpose: IBM z/Architecture (`s390x`) backend implementing PLT/GOT, relocations, TLS model handling, and `.eh_frame` fixups.
- Important symbols: `write_mid20`, PLT writers, relocation/scan methods, and TLS call relaxations inside `apply_reloc_alloc`.
- Dependencies/config: `E = S390X`; uses `ctx.got`, `ctx.gotplt`, `tp_addr`, `dtp_addr`, `needs_tlsld`, `NEEDS_GOTTP`, `NEEDS_TLSGD`; s390x TLS uses `__tls_get_offset` semantics rather than `__tls_get_addr`.
- Integration role: scan phase classifies relocations into GOT/PLT/TLS requirements; apply phase may rewrite TLS call sequences into cheaper IE/LE forms or NOPs depending on static vs dynamic const-ness.
- Risks: `R_390_*DBL` relocations require even addresses and explicitly error on odd targets; several TLS relocations rewrite opcodes in place, so exact instruction layouts are assumed.
- Study notes: the backend is conventional overall, but its TLS handling is notable because the runtime helper returns a TP-relative offset, not a final address.
