# Research: sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-general-dynamic-value-load-reloc.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-general-dynamic-value-load-reloc.s`
Same relocation shape as the previous file, but with a value load (`lwz 3, 0(3)`) after `__tls_get_addr`. The purpose is to prove the relocation lowering is identical regardless of whether the resolved TLS pointer is used as an address or dereferenced immediately.
