# Research: sources/llvm-project/llvm/test/MC/M68k/Relocations/tls.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/M68k/Relocations/tls.s`
Tests TLS relocation syntax and symbol-table output for `@TPOFF`, `@GOTTPOFF`, `@TLSGD`, `@TLSLD`, and `@TLSLDM`. This is the key M68k TLS MC file in the subset, since it checks both textual disassembly and the exact relocation names visible in `llvm-readelf`.
