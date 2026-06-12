# Research: sources/llvm-project/mlir/include/mlir/Dialect/SCF/Utils/AffineCanonicalizationUtils.h

## Purpose
Declares utilities for affine min/max canonicalization in SCF loop contexts.

## Important APIs/Data Structures
Defines `LoopMatcherFn` and declares `matchForLikeLoop`, `addLoopRangeConstraints`, `canonicalizeMinMaxOpInLoop`, and `rewritePeeledMinMaxOp`.

## Control Flow
Utilities match a loop induction variable to bounds/step, add loop range constraints to affine constraint systems, and rewrite affine min/max operations using loop bounds or peeled-loop facts.

## Dependencies
Forward declares affine maps, operations, fold results, rewriters, values, value ranges, `affine::FlatAffineValueConstraints`, and `scf::IfOp`. Depends on MLIR support aliases.

## Integration Points
Used by SCF loop canonicalization and peeling utilities/passes to simplify affine expressions inside structured loops.

## Risks
Canonicalization correctness depends on precise loop range constraints and signedness/step interpretation. Over-aggressive simplification could change boundary behavior, especially after peeling.

## Test/Build Signals
Tests should cover affine min/max simplification inside for-like loops, constraint construction for dynamic/static bounds, and peeled-loop rewrites for full and partial iterations.
