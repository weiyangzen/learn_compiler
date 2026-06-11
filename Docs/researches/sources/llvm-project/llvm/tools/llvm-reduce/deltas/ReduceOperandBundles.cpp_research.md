# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceOperandBundles.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceOperandBundles.cpp`
Reduces operand bundles on `CallBase` users by rebuilding calls with only selected bundles. `OperandBundleRemapper` enumerates removable bundle indexes, preserving tags like `convergencectrl` via `shouldKeepBundleTag`; `maybeRewriteCallWithDifferentBundles` clones the call with a filtered bundle list. Dependencies are `InstVisitor`, `CallBase::Create`, and operand-bundle APIs. Risk is correctness around special bundle semantics, which is why convergence-control bundles are never stripped here.
