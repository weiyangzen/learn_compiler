# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-clflushopt.s

Source group: `group-007160-442d9c49c642`
Grouped report: `Docs/researches/groups/group-007160-442d9c49c642_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-clflushopt.s`
- Purpose: single-instruction test for `clflushopt` on Znver2.
- Important symbols/config: expects `MayLoad`, `MayStore`, and `HasSideEffects (U)` to all be set for `clflushopt (%rax)`.
- Dependencies/integration: checks that `llvm-mca` classifies cache-line flush as an address-using side-effecting memory operation and attributes AGU pressure.
- Notable visible behavior: modeled as `1` uOp, latency `4`, throughput `0.33`, with only AGU resource pressure.
- Risks/study notes: very narrow coverage; correctness here is mostly about flags/classification rather than realistic cache-flush timing.
