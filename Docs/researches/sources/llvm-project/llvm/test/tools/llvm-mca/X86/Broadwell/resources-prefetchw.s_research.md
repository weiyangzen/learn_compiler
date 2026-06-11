# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-prefetchw.s

Source group: `group-007097-cc3f3e5040d7`
Grouped report: `Docs/researches/groups/group-007097-cc3f3e5040d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-prefetchw.s`
- Purpose: checks `prefetch` and `prefetchw` modeling on Broadwell.
- Important symbols/configuration: both are 1 uOp, latency 5, throughput 0.50, and flagged as both `MayLoad` and `MayStore`.
- Dependencies/integration: validates prefetch-hint classification and the choice to account only load-port pressure (`BWPort2/3`) rather than normal execution pressure.
- Risks: semantic flags are the main brittleness here; if prefetch hints are reclassified away from `MayStore`, this test changes.
- Study notes: compact example showing that `llvm-mca` treats prefetch hints as memory-affecting operations even without architectural register results.
