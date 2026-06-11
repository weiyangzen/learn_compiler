# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceSinkDefsToUses.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceSinkDefsToUses.cpp`
Reorders IR by sinking definitions toward their uses when dominance permits. `sinkDefsToUsesInFunction` scans blocks backward, skips position-sensitive instructions (`alloca`, `phi`, EH pads, terminators), and moves a def just before a use if all other users are dominated by that use. Dependencies are `DominatorTree` and `moveBeforePreserving`. Risk is mainly around subtle motion legality beyond dominance; the pass uses conservative filters but is still movement-based rather than deletion-based.
