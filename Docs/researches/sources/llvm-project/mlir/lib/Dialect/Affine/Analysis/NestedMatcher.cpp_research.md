# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Analysis/NestedMatcher.cpp

## Purpose

`NestedMatcher.cpp` implements a small recursive pattern-matching utility for MLIR operations, specialized for querying nested affine operation structures. It supports matching arbitrary operation filters, affine `if` nodes, affine `for` nodes, and load/store predicates, returning trees of matched operations.

## Important APIs/data structures

- `NestedMatch` stores a matched `Operation *` and an `ArrayRef<NestedMatch>` of matched children. `NestedMatch::build` allocates both the match object and its child array from a thread-local `llvm::BumpPtrAllocator`.
- `NestedPattern` stores a filter function, nested child patterns, and a `skip` operation used to avoid matching the parent again during recursive walks.
- `NestedPattern::copyNestedToThis`, copy constructor, and assignment operator copy child patterns into the same thread-local bump allocator storage.
- `NestedPattern::getDepth()` returns the maximum nesting depth represented by the pattern.
- `NestedPattern::matchOne(Operation *, SmallVectorImpl<NestedMatch> *)` applies the local filter and recursively matches nested patterns.
- Namespace `mlir::affine::matcher` exposes constructors:
  - `Op(FilterFunctionType)`
  - `If(...)` overloads for child pattern, filter plus child, array of children, and filter plus array
  - `For(...)` overloads with the same forms
  - `isLoadOrStore(Operation &)` for affine load/store detection

## Control Flow

The matcher first rejects the `skip` operation and then applies the filter predicate. If a pattern has no nested children, it emits a `NestedMatch` with an empty child list. If it has nested patterns, each child pattern is copied, configured to skip the current operation, and matched by walking below the current operation. If any nested pattern produces no matches, the current operation is not considered a match. Otherwise, the current operation is wrapped with the child matches and appended to the result list.

The `If` and `For` factory helpers compose kind checks (`isa<AffineIfOp>` or `isa<AffineForOp>`) with optional caller filters. `Op` is the generic entry point for arbitrary predicates. `isLoadOrStore` is a reusable predicate used by loop vectorization analysis.

## Dependencies

The file depends on `mlir/Dialect/Affine/Analysis/NestedMatcher.h` for class declarations and `mlir/Dialect/Affine/IR/AffineOps.h` for affine operation classes. It uses LLVM allocator utilities and STL helpers, especially `llvm::BumpPtrAllocator` and `llvm::uninitialized_copy`.

## Integration Points

`LoopAnalysis.cpp` uses this matcher to query affine loop bodies for conditionals, unsupported region-holding operations, vector transfer operations supplied by a caller matcher, and affine loads/stores. The public factory functions in `mlir::affine::matcher` provide a compact DSL for analysis code that needs nested operation queries without implementing custom walks each time.

## Risks

- Allocation is thread-local and bump-pointer based; this is fast but implies the lifetime and reset policy are controlled outside this file by the owning API setup.
- `NestedPattern::operator=` calls `freeNested()` but only explicitly destroys nested pattern objects; storage is still allocator-owned.
- `matchOne` pushes a match for each nested pattern independently after that nested pattern succeeds. For multiple nested child patterns, this can create multiple entries rooted at the same operation rather than one combined child list, which callers must understand.
- Recursive matching relies on the `skip` field to avoid rematching the parent during walks; incorrect skip handling could cause surprising self-matches.

## Test/build signals

The file is built with the affine analysis support library. Functional coverage is likely indirect through affine loop analysis and transformation tests that use vectorization legality or nested pattern queries. Useful build signals are successful compilation of `NestedMatcher.h` clients and tests that assert loops with affine conditionals or nested load/store structures are accepted or rejected as expected.
