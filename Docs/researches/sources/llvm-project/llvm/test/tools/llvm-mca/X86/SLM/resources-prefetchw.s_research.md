# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-prefetchw.s

Source group: `group-007130-ebd0ba8761c6`
Grouped report: `Docs/researches/groups/group-007130-ebd0ba8761c6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-prefetchw.s`
- Purpose: validates SLM modeling of `prefetch` and `prefetchw`.
- Important configuration: only two instructions, both memory hints.
- Important symbols/data: both are modeled identically as `1` uOp, latency `3`, throughput `1.00`, marked as both `MayLoad` and `MayStore`; resource use is only `SLM_MEC_RSV`.
- Dependencies: `llvm-mca` handling of prefetch-class instructions and their side-effect/load-store flags.
- Integration role: keeps cache-hint instructions mapped to the memory engine rather than integer or FP execution units.
- Risks/study notes: the identical modeling suggests SLM MCA does not distinguish write-intent hint cost from generic prefetch cost.
