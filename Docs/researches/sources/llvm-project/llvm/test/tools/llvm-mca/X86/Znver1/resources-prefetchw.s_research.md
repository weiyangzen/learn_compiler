# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-prefetchw.s

Source group: `group-007156-1a501acfa609`
Grouped report: `Docs/researches/groups/group-007156-1a501acfa609_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-prefetchw.s`
- Purpose: tests prefetch hint instructions for Znver1.
- Important symbols/configuration: includes `prefetch` and `prefetchw`; both are modeled as 1 uop, latency 4, throughput 0.50, with both load/store flags.
- Dependencies/integration role: ensures LLVM MCA classifies prefetch hints as side-effectful memory-touching instructions rather than normal loads.
- Risks: no distinction beyond mnemonic spelling, so any future per-hint differentiation would require expanding the file.
- Study notes: pressure lands only on AGUs, consistent with address-generation-only modeling.
