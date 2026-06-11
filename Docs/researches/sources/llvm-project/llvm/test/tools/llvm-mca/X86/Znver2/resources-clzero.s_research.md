# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-clzero.s

Source group: `group-007160-442d9c49c642`
Grouped report: `Docs/researches/groups/group-007160-442d9c49c642_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-clzero.s`
- Purpose: single-instruction Znver2 test for AMD `clzero`.
- Important symbols/config: checks `HasSideEffects (U)` without explicit load/store markers.
- Dependencies/integration: validates that `llvm-mca` knows `clzero` exists for `znver2` and models it as a side-effecting instruction with AGU usage.
- Notable visible behavior: `1` uOp, latency `4`, throughput `0.33`, pressure only on `Zn2AGU0-2`.
- Risks/study notes: `clzero` is vendor-specific and model stability depends on backend support; the file does not prove architectural side effects beyond printed metadata.
