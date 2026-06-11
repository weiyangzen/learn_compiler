# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-prefetchw.s

Source group: `group-007160-442d9c49c642`
Grouped report: `Docs/researches/groups/group-007160-442d9c49c642_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-prefetchw.s`
- Purpose: covers `prefetch` and `prefetchw` memory hints.
- Important symbols/config: both are memory-only instructions and are marked as both loading and storing in the instruction-info table.
- Dependencies/integration: validates that `llvm-mca` models prefetch hints as address-generating memory side operations on Znver2.
- Notable visible behavior: each is `1` uOp, latency `4`, throughput `0.33`, with only AGU pressure.
- Risks/study notes: timing for prefetch hints is inherently abstract; practical value is in preserving classification and existence rather than exact port realism.
