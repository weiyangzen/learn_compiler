# Research: sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-local-exec-value-load-reloc.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-local-exec-value-load-reloc.s`
Value-load variant of the local-exec test: `paddi` followed by `lwz 3, 0(3)`. It exists to ensure no special-case regression when the computed TPREL address is immediately dereferenced.
