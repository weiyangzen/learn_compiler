# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-mwaitx.s

Source group: `group-007168-a3d950ab70ed`
Grouped report: `Docs/researches/groups/group-007168-a3d950ab70ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-mwaitx.s`
Purpose: model-check Znver3 handling of `monitorx` and `mwaitx`, two side-effecting wait/monitor instructions. Important configuration is that both are intentionally assigned extreme placeholder costs in the checks (`100` uOps, latency `100`, throughput `25.00`, `U` side effects) and heavy ALU pressure, with no memory-resource use despite their semantic interaction with memory ordering. Integration role is defensive: it keeps these instructions from being treated as cheap, ordinary ops inside `llvm-mca`. Risk: these are clearly synthetic scheduling values rather than realistic performance data, so the test protects model consistency, not microbenchmark fidelity.
