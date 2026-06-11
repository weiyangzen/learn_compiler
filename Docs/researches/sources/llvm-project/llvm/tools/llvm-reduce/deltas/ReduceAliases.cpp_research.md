# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceAliases.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceAliases.cpp`
Implements two global-symbol reductions: alias deletion and ifunc lowering. `reduceAliasesDeltaPass` rewrites alias uses to the aliasee before erasing; `reduceIFuncsDeltaPass` collects removable `GlobalIFunc`s and lowers their users via `lowerGlobalIFuncUsersAsGlobalCtor`. Dependencies are LLVM global-value APIs and `ModuleUtils`; integration role is a specialized reducer for symbol indirection. Risk is semantic change around initialization/runtime resolution, especially for ifunc lowering.
