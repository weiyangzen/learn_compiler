# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/SimplifyAffineWithBounds.cpp

## Purpose
This file implements value-bounds-based simplification for `affine.delinearize_index` of a disjoint `affine.linearize_index`. It recognizes matching trailing basis products and replaces matched portions with simpler pass-through, residual linearize, or residual delinearize operations.

## Important APIs/data structures
Important helpers are `buildProductExpr` and `tryMatchProduct`. `buildProductExpr` builds an affine product expression from static or dynamic basis elements, collecting dynamic basis values as symbols. `tryMatchProduct` uses `ValueBoundsConstraintSet::areEqual` to prove that a product of trailing basis elements on one side equals one trailing basis element on the other. The main pattern is `SimplifyDelinearizeOfLinearizeDisjoint`, exposed through `populateSimplifyAffineWithBoundsPatterns`.

## Control Flow
The pattern matches `AffineDelinearizeIndexOp` whose linear index is defined by an `AffineLinearizeIndexOp` with the `disjoint` property. It walks from the tail of the linearize and delinearize bases, alternately trying many-to-one and one-to-many product matches. If no trailing match is found, it fails. For partial matches, it creates residual prefix linearize/delinearize operations. For fully consumed delinearize bases without an outer bound, it materializes the outer result as zero, a pass-through input, or a residual linearize. It then emits matched group results: direct pass-through for one-to-one, new linearize for many-to-one, or new delinearize for one-to-many. The pass combines canonicalization patterns for affine linearize/delinearize with this value-bounds pattern and applies them greedily.

## Dependencies
The file depends on affine pass declarations, affine IR, affine transform declarations, arith constants, static value utilities, value-bounds interfaces, pattern rewriting, and the greedy rewrite driver.

## Integration Points
`populateSimplifyAffineWithBoundsPatterns` is reusable by other affine simplification pipelines. `SimplifyAffineWithBoundsPass` is a pass-level entry point and benefits from canonicalization patterns running before the more expensive value-bounds comparisons.

## Risks
The simplification only applies when the producer linearize op is marked disjoint. Matching is tail-oriented and stops at the first unmatched basis relationship, so non-trailing simplifications are not detected. Value-bounds equality may fail for relationships that are true but not provable. Creating residual ops can leave follow-up cleanup to canonicalization.

## Test/build signals
Tests should cover one-to-one, many-to-one, one-to-many, partial-prefix residuals, no-outer-bound full consumption, dynamic basis equality through value bounds, non-disjoint rejection, and unmatched-tail no-op behavior. Build coverage requires affine index ops, value-bounds interface, arith, and greedy rewriting.
