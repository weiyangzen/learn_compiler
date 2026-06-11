# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceValuesToReturn.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceValuesToReturn.cpp`
Rewrites functions to return an argument or instruction value earlier, sometimes changing the function return type and mutating callsites to match. Major logic is `rewriteFuncWithReturnType`, `canReplaceFuncUsers`, `shouldForwardValueToReturn`, and the two passes for arguments vs instructions. Dependencies are function/type mutation, callsite rewriting, CFG simplification, and attribute compatibility checks. Risks are very high: signature changes, return-attribute stripping, multi-function caller mutation, and only partial handling of mismatched call types.
