# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceOpcodes.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceOpcodes.cpp`
Replaces certain instructions/calls/intrinsics with operators likely to codegen more simply. Important helpers are `reduceIntrinsic`, `tryReplaceCallWithLoadStore`, `tryReplaceCallWithOperator`, and `reduceInstruction`; examples include div/rem to mul, add/sub to or, several AMDGPU intrinsics to simpler equivalents, and generic calls to loads/stores if their signature shape matches. Dependencies are IRBuilder, intrinsic declarations, and type/argument heuristics. Risk is high semantic drift and target-specific assumptions, but the pass explicitly aims at “simpler codegen” rather than equivalence.
