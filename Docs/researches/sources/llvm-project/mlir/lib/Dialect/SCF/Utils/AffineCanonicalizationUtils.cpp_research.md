# Research: sources/llvm-project/mlir/lib/Dialect/SCF/Utils/AffineCanonicalizationUtils.cpp

## Purpose

`AffineCanonicalizationUtils.cpp` implements SCF-specific helpers for simplifying `affine.min` and `affine.max` operations using facts from surrounding SCF loop ranges and loop peeling. It bridges SCF induction-variable structure into affine/presburger constraints so affine min/max canonicalization can prove tighter results inside transformed loops.

## Important APIs/data structures

- `scf::matchForLikeLoop()` recognizes induction variables owned by `scf.for`, `scf.parallel`, and `scf.forall` and returns their lower bound, upper bound, and step as `OpFoldResult`s.
- `scf::addLoopRangeConstraints()` appends loop-IV, bound, and step facts to a `FlatAffineValueConstraints` system.
- `scf::canonicalizeMinMaxOpInLoop()` discovers loop IV operands of a min/max op and invokes constrained affine simplification.
- `scf::rewritePeeledMinMaxOp()` adds loop-peeling invariants to simplify min/max operations in the peeled main loop or cleanup iteration.
- Internal helper `canonicalizeMinMaxOp()` calls `affine::simplifyConstrainedMinMaxOp()` and replaces the original op with an `AffineApplyOp`.

## Control Flow

The canonicalization path starts by scanning the target operation operands. Each operand is passed through a loop matcher; recognized IVs contribute range constraints, including `iv >= lb` and an upper bound derived from `lb`, `ub`, and a constant step. Once constraints are assembled, the utility asks affine analysis to simplify the constrained min/max map and rewrites the operation to a single `affine.apply`.

The peeled-loop path builds a smaller constraint system around `iv`, `ub`, and `step`. For the main peeled loop it asserts `ub - iv >= step`; for the partial iteration it asserts `ub - iv < step`. These invariants let affine simplification collapse expressions such as `min(step, ub - iv)` to the relevant operand.

## Dependencies

This file depends on affine analysis (`AffineStructures`, `Utils`, `AffineValueMap`), affine IR, SCF IR, static value utilities, `AffineMap`, and `PatternMatch`. Its constraint representation comes from `FlatAffineValueConstraints` and presburger support.

## Integration Points

The functions are public SCF utilities declared by `mlir/Dialect/SCF/Utils/AffineCanonicalizationUtils.h`. They are intended for loop transformations and canonicalization patterns that need to simplify affine min/max after unrolling, peeling, or loop-bound reasoning. The default matcher integrates with SCF loop-like owners while allowing callers to provide a custom `LoopMatcherFn`.

## Risks

Only constant step values are supported because the underlying integer polyhedron flow does not model semi-affine expressions. Incorrectly modeling the upper-bound constraint can make affine simplification unsound. Replacing a min/max with `affine.apply` changes operation shape, so callers must only invoke this when affine simplification has proved equivalence.

## Test/build signals

Build coverage comes through the `MLIRSCFUtils` library. Useful test signals are MLIR canonicalization or transform tests where affine min/max operations inside `scf.for`, `scf.parallel`, and `scf.forall` simplify only when loop bounds and peeling invariants prove the result, and fail gracefully for non-constant steps.
