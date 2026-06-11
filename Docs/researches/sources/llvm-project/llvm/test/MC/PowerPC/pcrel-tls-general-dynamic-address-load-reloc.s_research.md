# Research: sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-general-dynamic-address-load-reloc.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-general-dynamic-address-load-reloc.s`
Relocation test for PPC64 PC-relative TLS general-dynamic addressing with `paddi ... @got@tlsgd@pcrel` and `bl __tls_get_addr@notoc(x@tlsgd)`. It validates the pair `R_PPC64_GOT_TLSGD_PCREL34` plus `R_PPC64_TLSGD` and the call relocation `R_PPC64_REL24_NOTOC`; integration role is new PC-relative TLS syntax lowering.
