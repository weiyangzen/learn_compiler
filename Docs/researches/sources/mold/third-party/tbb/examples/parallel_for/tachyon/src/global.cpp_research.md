# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/global.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/global.cpp`
Central definition site for mutable globals shared across the renderer. Exposes `rootobj`, `lightlist`, `numlights`, `numobjects`, `rt_mem_in_use`, `parinitted`, and `graphicswindowopen`. Integration is broad: intersection, shading, memory accounting, and API init all rely on this file. Risk: pervasive global state complicates thread safety and scene reentrancy.
