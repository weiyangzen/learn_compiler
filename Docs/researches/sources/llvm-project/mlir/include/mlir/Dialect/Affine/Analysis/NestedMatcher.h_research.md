# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/Analysis/NestedMatcher.h

## Purpose
Declares a scoped nested-pattern matcher for identifying nested affine IR structures such as loops, conditionals, and load/store patterns.

## Important APIs/data structures
`NestedMatch` stores a matched operation plus child matches in a bump allocator. `NestedPattern` stores child patterns and a filter function. `NestedPatternContext` owns the allocator and enforces single active context. `matcher::For`, `If`, `Op`, and filter predicates build common patterns.

## Control flow
Users create a `NestedPatternContext`, build a pattern tree, call `match(Operation *, matches)`, and consume top-level `NestedMatch` results before the context is destroyed.

## Dependencies
Uses MLIR operations/builtin ops and LLVM `BumpPtrAllocator`; filter functions use `std::function`.

## Integration points
Loop vectorization analysis uses nested matchers to identify imperfectly nested loop structures and memory-access patterns.

## Risks
Matches and nested patterns must not outlive `NestedPatternContext`. Only one active context is supported by static allocator pointers, so nested or concurrent use in the same thread would assert.

## Test/build signals
Tests should cover nested `For`/`If`/load-store matching, filter rejection, context lifetime behavior, and imperfectly nested loop structures.
