# Research: sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-initial-exec-value-load-reloc.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-initial-exec-value-load-reloc.s`
Same initial-exec relocation coverage, but the second instruction is `lwzx` instead of address arithmetic. It guards the indexed-load parser and relocation attachment path for `x@tls@pcrel`.
