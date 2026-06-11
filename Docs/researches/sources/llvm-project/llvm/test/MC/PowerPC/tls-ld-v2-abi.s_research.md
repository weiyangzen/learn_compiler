# Research: sources/llvm-project/llvm/test/MC/PowerPC/tls-ld-v2-abi.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/tls-ld-v2-abi.s`
Purpose: exhaustive ELFv2 local-dynamic TLS modifier coverage across short, medium, large, adjusted, and non-adjusted DTPREL forms, plus data relocation `R_PPC64_DTPREL64`. Important symbols are functions `short_offset`, `medium_offset`, `medium_not_adjusted`, `large_offset`, `not_adjusted`, and TLS object `i`; `.localentry` and `.abiversion 2` establish ABI v2 code shape. Integration role: acts as the PPC64 ELFv2 DTPREL modifier matrix. Risk/study note: valuable study file for mapping each suffix (`@ha`, `@highera`, `@highesta`, etc.) to exact relocation names.
