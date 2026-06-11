# Research: sources/llvm-project/llvm/lib/Transforms/ObjCARC/DependencyAnalysis.cpp

Source group: `group-006669-9889db2975eb`
Grouped report: `Docs/researches/groups/group-006669-9889db2975eb_research.md`

## `sources/llvm-project/llvm/lib/Transforms/ObjCARC/DependencyAnalysis.cpp`
- Purpose: ARC-specific dependence queries for deciding when retain/release/autorelease transformations are safe.
- Important symbols/config: core predicates are `CanAlterRefCount`, `CanDecrementRefCount`, `CanUse`, `Depends`, and CFG walker `findDependencies`; `findSingleDependency` is the exported single-hit query.
- Dependencies/integration: depends on `ProvenanceAnalysis`, `AAResults` through `PA`, ARC instruction classification helpers, and CFG predecessor/successor walks.
- Risks/study notes: analysis is intentionally conservative around unknown calls, autorelease pools, and atomic visibility; `findDependencies` only returns success when visited predecessors are postdominated in a way that avoids unsafe cross-path assumptions.
