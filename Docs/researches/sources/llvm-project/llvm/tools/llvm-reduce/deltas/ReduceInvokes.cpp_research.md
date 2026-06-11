# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInvokes.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInvokes.cpp`
Turns selected `invoke` terminators into plain `call`s via `changeToCall`. It only runs on functions with a personality function and leaves dead EH blocks for later cleanup. Dependencies are LLVM EH instruction APIs and local transforms. Risk is explicit in the comment: CFG debris is likely left behind, so this pass relies on later unreachable/basic-block cleanup to finish the job.
