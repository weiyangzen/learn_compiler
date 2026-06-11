# Research: sources/llvm-project/llvm/lib/Transforms/IPO/ConstantMerge.cpp

Source group: `group-006645-7805dfa68b0a`
Grouped report: `Docs/researches/groups/group-006645-7805dfa68b0a_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/ConstantMerge.cpp`
- Purpose: canonicalizes duplicate global constants so multiple identical constant globals share one backing definition.
- Important symbols/configuration: `FindUsedValues`, `IsBetterCanonical`, `isUnmergeableGlobal`, `makeMergeable`, `replace`, and the iterative `mergeConstants()` loop; statistic `NumIdenticalMerged`.
- Dependencies/integration: uses `DenseMap<Constant *, GlobalVariable *>` keyed by initializer identity, debug-info copying via `DIGlobalVariableExpression`, alignment merging via `DataLayout`, and module globals iteration with early-increment ranges.
- Risks/study notes: merging is conservative around `llvm.used`, thread-local globals, sections, non-default address spaces, weak-for-linker values, metadata beyond debug locs, and comdat mismatches. The iterative loop matters because merging one constant can expose more merge opportunities through rewritten initializers.
