# Research: sources/llvm-project/mlir/include/mlir/Transforms/FoldUtils.h

## Purpose

`FoldUtils.h` declares `OperationFolder`, a utility for folding operations while uniquing and hoisting constants produced during folding.

## Important APIs and Data Structures

- `OperationFolder(MLIRContext *, OpBuilder::Listener *)` constructs folder state and an `IRRewriter`.
- `tryToFold(Operation *, bool *inPlaceUpdate, int maxIterations)` folds and replaces/erases or updates an operation.
- `insertKnownConstant(Operation *, Attribute)` registers or deduplicates an existing constant.
- `notifyRemoval(Operation *)` removes externally erased constants from bookkeeping.
- `clear()` drops cached constants.
- `getOrCreateConstant(Block *, Dialect *, Attribute, Type)` materializes or reuses constants.
- Internal maps track constants per insertion region and dialect references.

## Control Flow

Clients pass operations to `tryToFold`. The folder obtains fold results, converts attribute fold results into constants, replaces uses with folded values, erases fully folded ops, or repeats in-place folds up to the iteration limit. Constants are uniqued by dialect, attribute, and type and may be hoisted to legal scopes.

## Dependencies

The header depends on MLIR builders, dialects, dialect interfaces, pattern match/rewrite infrastructure, and fold interfaces.

## Integration Points

Greedy pattern rewrite drivers, canonicalization passes, and conversion utilities use folding to simplify IR and avoid duplicate constants. Dialects participate through fold hooks and `DialectFoldInterface`.

## Risks

External deletion of folder-owned constants without `notifyRemoval` can corrupt caches. Constant uniquing is dialect-sensitive because dialects can materialize identical attributes differently. In-place fold iteration needs limits to avoid non-convergent folding.

## Test and Build Signals

Signals include folding tests for replacement/erase/in-place updates, constant deduplication and hoisting tests, listener notification tests, `notifyRemoval` coverage, and canonicalization pipelines with verifier-clean output.
