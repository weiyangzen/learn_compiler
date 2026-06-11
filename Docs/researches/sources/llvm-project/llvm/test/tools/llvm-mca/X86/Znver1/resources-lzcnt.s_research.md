# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-lzcnt.s

Source group: `group-007156-1a501acfa609`
Grouped report: `Docs/researches/groups/group-007156-1a501acfa609_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-lzcnt.s`
- Purpose: Znver1 coverage for `lzcnt` across 16/32/64-bit and register/memory operands.
- Important symbols/configuration: the file is small and focused; checks distinguish 2-cycle register forms from 6-cycle load forms.
- Dependencies/integration role: validates ABM/LZCNT instruction scheduling and canonical X86 mnemonic handling in MCA.
- Risks: only one representative register for each width is used, so partial-register corner cases are outside scope.
- Study notes: register forms are 1 uop, throughput 0.25; memory forms add one AGU-backed load uop and throughput 0.50, mirroring the `popcnt` pattern except with higher register latency.
