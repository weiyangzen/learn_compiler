# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-mwaitx.s

Source group: `group-007160-442d9c49c642`
Grouped report: `Docs/researches/groups/group-007160-442d9c49c642_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-mwaitx.s`
- Purpose: validates existence/classification of AMD `monitorx` and `mwaitx`.
- Important symbols/config: both instructions are marked `HasSideEffects (U)` and have no operands in this test.
- Dependencies/integration: ensures system/power-management instructions are accepted by `llvm-mca` for `znver2` and printed with stable instruction-table metadata.
- Notable visible behavior: both are `1` uOp, latency `100`, throughput `0.25`, with no explicit resource pressure.
- Risks/study notes: these are modeled abstractly, so the file is mainly a feature-presence and side-effect regression test.
