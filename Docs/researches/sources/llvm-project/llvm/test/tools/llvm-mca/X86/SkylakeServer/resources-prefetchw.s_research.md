# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-prefetchw.s

Source group: `group-007153-b6be957b35f4`
Grouped report: `Docs/researches/groups/group-007153-b6be957b35f4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-prefetchw.s`
- Purpose: checks prefetch hints `prefetch` and `prefetchw`.
- Important symbols/config: both are modeled identically here: 1 uOp, latency 5, throughput 0.5, with both load and store flags.
- Dependencies/integration: exercises prefetch instruction parsing and memory-hint modeling rather than ordinary execution semantics.
- Risks/study notes: the equal treatment of `prefetch` and `prefetchw` is itself part of what is being asserted; changes in hint differentiation would show up here.
