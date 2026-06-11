# Research: sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-initial-exec-address-load-reloc.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-initial-exec-address-load-reloc.s`
Tests initial-exec PC-relative TLS sequence using `pld ... @got@tprel@pcrel` followed by `add ... x@tls@pcrel`. Important emitted relocations are `R_PPC64_GOT_TPREL_PCREL34` and `R_PPC64_TLS`; note the TLS relocation applies at a byte-displaced field inside the instruction.
