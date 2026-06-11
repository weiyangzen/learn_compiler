# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-prefetchw.s

Source group: `group-007092-6d74f284e79b`
Grouped report: `Docs/researches/groups/group-007092-6d74f284e79b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-prefetchw.s`
- Purpose: validates prefetch instruction modeling for `prefetch` and `prefetchw`.
- Important symbols/configuration: both instructions are checked as 1 uOp, latency 5, throughput 1.00, and marked as both `MayLoad` and `MayStore`.
- Dependencies/integration role: ensures non-binding memory-hint instructions still produce stable `llvm-mca` table output under BdVer2.
- Risks: `prefetch` classification is often model-specific; changes to side-effect or memory-flag treatment can break this file even if arithmetic scheduling is untouched.
- Study notes: all resource pressure is on AGU/load-side resources, with identical modeling for `prefetch` and `prefetchw` in this target.
