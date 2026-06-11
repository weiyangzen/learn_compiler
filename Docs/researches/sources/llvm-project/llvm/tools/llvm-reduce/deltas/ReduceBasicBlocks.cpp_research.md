# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceBasicBlocks.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceBasicBlocks.cpp`
Reduces CFG structure by deleting non-entry blocks, rewriting branch/switch terminators, and optionally removing unreachable blocks. Important helpers are `replaceBranchTerminator`, `removeUninterestingBBsFromSwitch`, `reduceBasicBlocksDeltaPass`, and `reduceUnreachableBasicBlocksDeltaPass`; it uses `simpleSimplifyCFG` after structural edits. Dependencies include CFG traversal, terminator classes, and local simplification utilities. Risks are numerous verifier edge cases around EH pads, `catchswitch`, indirect branches, and the explicit choice to skip functions already containing unreachable blocks in the main basic-block pass.
