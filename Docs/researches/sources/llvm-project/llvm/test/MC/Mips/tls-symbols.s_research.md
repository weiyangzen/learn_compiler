# Research: sources/llvm-project/llvm/test/MC/Mips/tls-symbols.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/tls-symbols.s`
Ensures use of TLS relocation variants (`%tlsgd`, `%dtprel_*`, `%tprel_*`, `%gottprel`) marks undefined symbols as TLS symbols in the ELF symbol table. Important symbols `foo1`..`foo6` are all `.hidden`; integration-wise this protects semantic tagging derived from relocation kind rather than declaration syntax.
