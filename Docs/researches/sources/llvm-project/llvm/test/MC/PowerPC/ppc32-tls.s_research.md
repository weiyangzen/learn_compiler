# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc32-tls.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc32-tls.s`
Parser and relocation test for 32-bit PPC TLS call syntax around `__tls_get_addr`, covering `@tlsgd`, `@tlsld`, `@plt`, addends, and a few intentionally odd but accepted spellings. It also includes negative parsing cases under `ERR`; this is effectively the grammar and relocation contract for PPC32 TLS call expressions.
