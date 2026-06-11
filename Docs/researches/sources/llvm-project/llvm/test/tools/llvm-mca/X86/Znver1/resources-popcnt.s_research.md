# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-popcnt.s

Source group: `group-007156-1a501acfa609`
Grouped report: `Docs/researches/groups/group-007156-1a501acfa609_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-popcnt.s`
- Purpose: Znver1 coverage for `popcnt` across 16/32/64-bit and register/memory forms.
- Important symbols/configuration: mirrors the structure of `lzcnt.s`, with explicit checks for load penalties and identical ALU spreading.
- Dependencies/integration role: validates POPCNT scheduling data and X86 instruction-table emission in MCA.
- Risks: like `lzcnt`, this is narrow and does not probe flag-consumer interactions.
- Study notes: register forms are very cheap at 1 cycle / 0.25 throughput; memory forms add one load uop and rise to 5-cycle latency / 0.50 throughput.
