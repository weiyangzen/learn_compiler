# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-prefetchw.s

Source group: `group-007168-a3d950ab70ed`
Grouped report: `Docs/researches/groups/group-007168-a3d950ab70ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-prefetchw.s`
Purpose: validate prefetch hint instructions `prefetch` and `prefetchw` on Znver3. Important checks mark both as `MayLoad` and `MayStore`, `1` uOp, latency `5`, throughput `0.33`, with pressure only on AGUs/LSU/load resources and none on ALU/FP units. Integration role is making sure non-temporal cache-hint ops still participate in the memory pipeline model and are not optimized away as zero-cost pseudo-ops. Risk/study note: both hints are modeled identically here, so the test enforces scheduler uniformity rather than semantic distinction.
