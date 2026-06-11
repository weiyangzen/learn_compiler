# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInlineCallSites.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInlineCallSites.cpp`
Attempts to simplify by inlining selected calls. Important configuration is `-reduce-callsite-inline-threshold`; helpers `hasOnlyOneCallUse`, `inlineWillReduceComplexity`, and `reduceCallSites` gate inlining based on size and use-count heuristics before calling `InlineFunctionImpl`. Dependencies are LLVM inliner utilities and call graph semantics. Risks are deliberate: inlining can trigger simplifications beyond the single local change, and the heuristics are complexity-oriented rather than strictly size-preserving.
