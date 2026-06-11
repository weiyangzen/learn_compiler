# Research: sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-local-exec-address-load-reloc.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-local-exec-address-load-reloc.s`
Minimal local-exec PC-relative TLS test using `paddi 3, 13, x@TPREL, 0`. It ensures `x@TPREL` lowers to `R_PPC64_TPREL34`.
