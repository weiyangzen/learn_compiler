# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-prefetchw.s

Source group: `group-007128-a8d043076658`
Grouped report: `Docs/researches/groups/group-007128-a8d043076658_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-prefetchw.s`
- Purpose: checks Lunarlake modeling for `prefetch` and `prefetchw`.
- Important config/symbols: both instructions are marked `MayLoad` and `MayStore`, each as 1 uOp, 4-cycle latency, `0.33` throughput.
- Dependencies: standard `llvm-mca` + `FileCheck` flow on x86_64 Lunarlake.
- Integration role: ensures prefetch hints are represented as memory-affecting operations rather than ordinary loads/stores.
- Risks: prefetch semantics are advisory and platform-specific; scheduler assumptions may be intentionally approximate.
- Study notes: both variants are modeled identically and use only load-port pressure on 20/21/22.
