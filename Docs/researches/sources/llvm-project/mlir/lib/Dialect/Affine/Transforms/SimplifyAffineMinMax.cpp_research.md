# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/SimplifyAffineMinMax.cpp

## Purpose
This file implements simplification of affine min, max, and apply operations using value-bounds reasoning and canonicalization. It removes redundant min/max results when one expression can be proven to dominate another.

## Important APIs/data structures
Public APIs include `simplifyAffineMinOp`, `simplifyAffineMaxOp`, and `simplifyAffineMinMaxOps`. The core template `simplifyAffineMinMaxOp` constructs `ValueBoundsConstraintSet::Variable`s for each affine map result and uses `ValueBoundsConstraintSet::strongCompare` with `LT` for min and `GT` for max. `llvm::IntEqClasses` groups results with common proven bounds. Rewrite patterns handle `AffineMaxOp`, `AffineMinOp`, and `AffineApplyOp`.

## Control Flow
For each min/max op, the simplifier maps every result expression to a variable, compares variables pairwise across equivalence classes, merges classes when a bound relation is proven, and keeps the strongest bound expression per class. If fewer result classes remain, it rebuilds the affine map with all original dims and symbols represented as symbols and updates the op in place. `simplifyAffineMinMaxOps` applies this logic to a provided op list, then runs affine min/max canonicalization greedily. The pass adds min/max canonicalization, min/max simplification, and affine apply composition patterns and applies them greedily to the function-like operation.

## Dependencies
The file depends on affine pass declarations, affine IR, affine transform utilities, pattern rewriting, function interfaces, value-bounds interfaces, greedy rewriting, LLVM equivalence classes, and debug logging.

## Integration Points
The public simplification APIs are used by transform dialect ops and can be called directly by other affine transformations. `SimplifyAffineMinMaxPass` provides a pass pipeline entry that canonicalizes both affine min/max and affine apply composition involving affine min.

## Risks
Simplification power depends on `ValueBoundsConstraintSet::strongCompare`; incomparable expressions remain unchanged. The rebuilt map changes dims into symbol slots, so operand ordering and canonicalization are important. Greedy pattern application can fail to converge and then signals pass failure. There is a duplicate `bestDstLoopDepth`-style guard in unrelated code, but this file itself has straightforward no-change handling.

## Test/build signals
Tests should cover provably redundant min and max results, incomparable expressions, multiple equivalence classes, affine apply composition with min, no-change behavior, and greedy convergence failure paths if injectable. Build coverage requires value-bounds and affine rewrite infrastructure.
