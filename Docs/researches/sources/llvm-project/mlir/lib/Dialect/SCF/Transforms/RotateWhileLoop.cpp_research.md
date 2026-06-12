# Research: sources/llvm-project/mlir/lib/Dialect/SCF/Transforms/RotateWhileLoop.cpp

## Purpose
This file registers a rewrite pattern that rotates `scf.while` loops into a form guarded by a zero-trip check. It is a pattern-level entry point around the implementation in `WrapInZeroTripCheck.cpp`.

## Important APIs/data structures
- `RotateWhileLoopPattern` is an `OpRewritePattern<scf::WhileOp>`.
- `scf::wrapWhileLoopInZeroTripCheck(whileOp, rewriter, forceCreateCheck)` performs the actual rewrite.
- `populateSCFRotateWhileLoopPatterns(RewritePatternSet &)` registers the pattern.

## Control Flow
The pattern calls `wrapWhileLoopInZeroTripCheck` with `forceCreateCheck = false`. That setting lets do-while-shaped loops be returned unchanged, preventing infinite recursion in greedy rewrite drivers. Since the wrapped helper may return the same operation instead of signaling failure for an already-rotated/do-while loop, the pattern succeeds only when the returned while op differs from the input.

## Dependencies
The file depends on SCF pattern declarations and SCF IR. It does not define a pass directly; it contributes patterns to callers.

## Integration Points
Callers use `populateSCFRotateWhileLoopPatterns` to compose while-loop rotation with other SCF rewrite patterns. The concrete IR transformation is shared with `wrapWhileLoopInZeroTripCheck`, so changes there directly affect this pattern.

## Risks
The success check depends on pointer inequality with the returned loop because the helper does not have a full failure mechanism for do-while loops. If the helper behavior changes, this pattern's recursion guard needs to be re-evaluated. Greedy drivers must keep `forceCreateCheck` false to avoid repeatedly wrapping already rotated loops.

## Test/build signals
Tests should cover rotation of a normal while loop, no rewrite for do-while form, and stable greedy application without infinite rewriting. Build coverage only needs SCF IR and pattern declarations, plus the linked zero-trip-check helper implementation.
