# Research: sources/llvm-project/llvm/unittests/Transforms/IPO/MergeFunctionsTest.cpp

Source group: `group-007268-f58f5881dc01`
Grouped report: `Docs/researches/groups/group-007268-f58f5881dc01_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/IPO/MergeFunctionsTest.cpp`
Purpose: verifies positive and negative behavior of `MergeFunctionsPass` at module and function-set entry points.

Important symbols: `MergeFunctionsPass::runOnModule` and `runOnFunctions`. The IR fixtures define two nearly identical internal helper functions; positive tests expect `_slice_add10` and `_slice_add10_alt` to merge, negative tests change the return value in one clone to prevent merging.

Dependencies/integration: depends on `MergeFunctions.h`, parser, `SetVector`, and gtest. Integration role is to pin the public pass helpers’ return values and remapping behavior when identical functions are detected.

Risks: tests do not inspect rewritten IR beyond boolean/result-map outcomes, so they won’t catch subtler semantic issues in merged callsites. They also assume the canonical surviving function is `_slice_add10`.

Study notes: `TrueOutputFunctionsTest` shows the lower-level API shape: a map from original functions to merged replacement. This is useful if studying consumers that want merge results without running a full module pass.
