# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceAttributes.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceAttributes.cpp`
Walks globals, functions, and calls to remove selected attributes while preserving combinations needed for validity. The `AttributeRemapper` visitor reconstructs `AttributeList`s and handles special cases like `NoInline`/`OptimizeNone`, `StrictFP`, and `Convergent` with controlled convergence intrinsics present. Dependencies are LLVM attribute APIs, `InstVisitor`, and intrinsics lookup; integration role is a fine-grained reducer aligned with IR complexity scoring. Risk centers on subtle semantic/verification coupling for attributes, especially convergence and FP constraints.
