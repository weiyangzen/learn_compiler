# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-tls-relocs-double-01.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-tls-relocs-double-01.s`
Purpose: TLS relocation coverage for an 8-byte `.tbss` symbol accessed with floating-point indexed double instructions (`lfdx`, `stfdx`). Important symbol is `myDouble`; relocation expectations mirror the scalar TLS pattern but with fewer `R_PPC64_TLS` uses. Integration role: confirms floating-point indexed ops accept `@tls` the same way integer ops do. Risk/study note: narrow file, but it prevents type-specific gaps in TLS operand handling.
