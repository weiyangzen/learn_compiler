# Research: sources/llvm-project/mlir/include/mlir/Query/Matcher/SliceMatchers.h

## Purpose
This header defines mlir-query matchers that expose MLIR slice analysis. They match backward definition slices and forward user slices rooted at operations selected by an inner matcher.

## Important APIs/Data Structures
- `BackwardSliceMatcher<Matcher>` computes a bounded-depth backward slice after the inner matcher accepts the root.
- `PredicateBackwardSliceMatcher<BaseMatcher, Filter>` computes a backward slice and stops traversal where a filter matcher matches.
- `PredicateForwardSliceMatcher<BaseMatcher, Filter>` computes a forward slice and stops traversal where a filter matcher matches.
- Factory helpers `m_GetDefinitions`, `m_GetAllDefinitions`, `m_GetDefinitionsByPredicate`, and `m_GetUsersByPredicate` construct the matcher objects.

## Control Flow
Each matcher first evaluates its inner matcher on the root operation. Backward matchers configure `BackwardSliceOptions` with inclusivity and omission flags, install a filter when needed, call `getBackwardSlice`, and report a match if the slice contains useful operations. The bounded-depth matcher tracks per-operation depths by inspecting operands and defining operations or parent ops of block arguments. Forward predicate matching configures `ForwardSliceOptions` and calls `getForwardSlice`.

## Dependencies
The header depends on `mlir/Analysis/SliceAnalysis.h` and core `Operation` support. It uses `SetVector`, `DenseMap`, `BackwardSliceOptions`, `ForwardSliceOptions`, and the concrete matcher API shape expected by `MatchersInternal.h`.

## Integration Points
These matchers can be registered with the query matcher registry and executed through `DynMatcher` and `MatchFinder`. They provide a query-facing abstraction over `getBackwardSlice` and `getForwardSlice`, allowing users to inspect dataflow neighborhoods around operations.

## Risks
The bounded-depth filter relies on depth bookkeeping performed while slice analysis traverses; missed block-argument parent ops or alternative traversal order can affect included operations. The implementation asserts backward slice success, so unexpected analysis failure would become an assertion failure in debug builds. Inclusive mode requires more than one operation to count as a nontrivial match.

## Test/Build Signals
Tests should cover bounded backward slices, all-definition slices, predicate stop conditions, forward user slices, inclusive versus exclusive results, block argument options, uses-from-above options, and deterministic local order. Build signals include query matcher compilation with slice analysis available.
