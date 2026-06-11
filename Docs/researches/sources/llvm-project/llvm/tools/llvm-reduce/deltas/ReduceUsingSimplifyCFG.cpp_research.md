# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceUsingSimplifyCFG.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceUsingSimplifyCFG.cpp`
Runs CFG simplification as a reduction primitive and provides branch-forcing passes. `reduceUsingSimplifyCFGDeltaPass` runs `simplifyCFG` on selected blocks; `reduceConditionalsTrue/FalseDeltaPass` force conditional branches to constants then call `simpleSimplifyCFG`; `reduceUnconditionalBranchDeltaPass` replaces unconditional branches with returns and simplifies. Dependencies are `TargetTransformInfo`, local CFG utilities, and `Utils::simpleSimplifyCFG`. Risks are structural aggressiveness and the fact that simplification may perform more cleanup than the single selected edge edit suggests.
