# Research: sources/llvm-project/llvm/test/MC/Mips/set-arch.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/set-arch.s`
Checks `.set arch=...` syntax for a wide span of ISA names (`mips1`..`mips64r6`, `octeon`, `octeon+`, `r4000`) and validates with one representative instruction per architecture. It exercises dynamic feature switching inside one file; risk is stale ISA-name mapping or failure to restore the correct feature set when moving between related variants.
