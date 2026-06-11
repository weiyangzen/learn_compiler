# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceOperandsSkip.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceOperandsSkip.cpp`
More advanced operand reduction that replaces an operand with a “more reduced” referenced value or earlier argument/definition rather than a fixed constant. Core ideas are `collectReferencedValues`, `classifyReductivePower`, and `opportunities`, which enumerate candidate replacements in a stable order compatible with `Oracle` counting. Dependencies include `DominatorTree`, operator traversal, and set/vector ordering. Risk is complexity: correctness depends on deterministic candidate ordering and the partial ordering used by `IsMoreReduced`.
