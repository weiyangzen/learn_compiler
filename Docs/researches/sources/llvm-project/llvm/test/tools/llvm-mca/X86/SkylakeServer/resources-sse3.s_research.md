# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-sse3.s

Source group: `group-007153-b6be957b35f4`
Grouped report: `Docs/researches/groups/group-007153-b6be957b35f4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-sse3.s`
- Purpose: validates SSE3 additions such as `addsub*`, horizontal add/sub, `lddqu`, duplication moves, and the `monitor`/`mwait` pair.
- Important symbols/config: horizontal ops are much heavier than plain packed arithmetic (3-4 uOps, throughput 2.0); `monitor` and `mwait` are modeled as long-latency side-effecting instructions, with `mwait` especially large (10 uOps).
- Dependencies/integration: depends on SSE3 instruction definitions plus special system-instruction metadata for `monitor`/`mwait`.
- Risks/study notes: this file combines ordinary SIMD scheduling with privileged-ish instructions. `mwait` and `monitor` are the clearest canaries for metadata regressions, while `hadd*`/`hsub*` guard the more complex horizontal execution model.
