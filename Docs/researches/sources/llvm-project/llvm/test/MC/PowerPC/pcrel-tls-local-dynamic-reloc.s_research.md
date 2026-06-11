# Research: sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-local-dynamic-reloc.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-local-dynamic-reloc.s`
Tests local-dynamic PC-relative TLS lowering, both address-load and value-load forms. It combines `@got@tlsld@pcrel`, `__tls_get_addr@notoc(x@tlsld)`, and `x@DTPREL`, expecting `R_PPC64_GOT_TLSLD_PCREL34`, `R_PPC64_TLSLD`, `R_PPC64_REL24_NOTOC`, and `R_PPC64_DTPREL34`; this is a high-value integration test for multi-relocation TLS sequences.
