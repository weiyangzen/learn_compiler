# Research: sources/llvm-project/llvm/test/MC/AArch64/tls-relocs.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/tls-relocs.s`
Purpose: exhaustive AArch64 TLS relocation coverage across local-dynamic, initial-exec, local-exec, and TLS descriptor forms.
Important symbols/configuration: many relocation syntaxes: `:dtprel_*:`, `:gottprel*:`, `:tprel_*:`, `:tlsdesc*:`; local TLS symbols `local0/local1`; explicit `.tlsdesccall`.
Dependencies/integration: stresses fixup classification, final ELF relocation kinds, symbol typing (`STT_TLS`), and pretty-printed encodings.
Risks/study notes: effectively a reference catalog for AArch64 TLS relocation spellings in LLVM MC.
