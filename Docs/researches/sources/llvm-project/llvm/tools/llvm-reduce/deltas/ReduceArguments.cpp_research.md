# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceArguments.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceArguments.cpp`
Reduces function parameters by cloning functions with fewer arguments and rewriting direct `CallInst` callsites. Key helpers are `callingConvRequiresArgument`, `replaceFunctionCalls`, `shouldRemoveArguments`, and `allFuncUsersRewritable`; the pass deletes instructions that directly use removed arguments, maps removed args to defaults in `CloneFunction`, then replaces the old function. Dependencies include IR cloning, intrinsic/calling-convention rules, and `Utils::getDefaultValue`. Risks are deliberate refusal to handle non-`CallInst` callsites, ABI/calling-convention sensitivity, and potentially aggressive deletion of argument-using instructions.
