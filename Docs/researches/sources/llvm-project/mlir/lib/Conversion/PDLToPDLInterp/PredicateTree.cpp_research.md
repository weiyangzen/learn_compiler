# Research: sources/llvm-project/mlir/lib/Conversion/PDLToPDLInterp/PredicateTree.cpp

## Purpose
Builds and merges matcher predicate trees for PDL patterns. It extracts positional predicates from each pattern, chooses roots and upward traversals, orders shared predicates by a cost model, and emits a tree of `MatcherNode` objects.

## Important APIs/data structures
Major helpers include `getTreePredicates`, `getNonTreePredicates`, `detectRoots`, `buildCostGraph`, `visitUpward`, and `buildPredicateList`. `ParentMaps` records traversal parents per candidate root. `OrderedPredicate` tracks a unique position/question with primary and secondary frequencies, tie-breaking ID, and pattern-to-answer map. `OrderedPredicateList` binds a pattern/root to its predicate set.

## Control Flow
Per pattern, candidate roots are detected from unused PDL operations, then a root-ordering graph is built over shared connector values. `OptimalBranching` chooses a minimum-cost traversal tree. The selected root is walked downward first; additional roots are reached by upward user traversal from connector positions. Non-tree predicates such as literal constants, native constraints, and standalone results are appended. Across all patterns, predicates are uniqued, scored, sorted, topologically adjusted for native-constraint result dependencies, propagated into a matcher CFG, folded from single-case switches to boolean nodes, and terminated with an exit node.

## Dependencies
Depends on local `PredicateTree.h` and `RootOrdering.h`, PDL ops/types, builtin module ops, `MapVector`, `SmallPtrSet`, `TypeSwitch`, debug logging, queues, and standard algorithms.

## Integration Points
Called by `PatternLowering::lower` in `PDLToPDLInterp.cpp`. Produces matcher nodes consumed directly by PDLInterp generation and populates `valueToPosition` for rewriter inputs.

## Risks
Root detection and cost-graph assumptions require connected candidate roots except for single-root patterns. Predicate dependency ordering is especially important for constraint results. Variadic operand/result positions change from indexed positions to groups after the first range value, which can affect equality and null checks.

## Test/build signals
Tests should include multi-root patterns, explicit rewrite roots, upward traversals through users, variadic groups, native constraints producing results, duplicate PDL values requiring equality predicates, and switch folding behavior. Debug output is guarded under `pdl-predicate-tree`.
