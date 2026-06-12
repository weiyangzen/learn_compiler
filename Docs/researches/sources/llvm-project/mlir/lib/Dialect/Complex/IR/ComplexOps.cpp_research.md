# Research: sources/llvm-project/mlir/lib/Dialect/Complex/IR/ComplexOps.cpp

## Purpose
This file implements verification, folding, and canonicalization for Complex dialect operations. It handles constants, bitcasts, complex construction/extraction, and algebraic simplifications for common complex operations.

## Important APIs/data structures
Important methods include `ConstantOp::fold`, `ConstantOp::isBuildableWith`, `ConstantOp::verify`, `BitcastOp::fold`, `BitcastOp::verify`, `BitcastOp::getCanonicalizationPatterns`, `CreateOp::fold`, `ReOp::fold`, `ImOp::fold`, and fold methods for `AddOp`, `SubOp`, `NegOp`, `LogOp`, `ExpOp`, `ConjOp`, `MulOp`, and `DivOp`.

Canonicalization patterns include `MergeComplexBitcast`, `MergeArithBitcast`, and templated `FoldComponentNeg`.

## Control Flow
Constants fold to their attribute and verify as two float/integer attributes matching the complex element type. Bitcasts fold identity casts, verify that exactly one side is complex and bitwidths match, and canonicalize adjacent complex/arith bitcasts. `complex.create` folds from matching `re`/`im` extractions. `re` and `im` fold constants or `complex.create`, and can fold components of `complex.neg(complex.create(...))` to `arith.negf`. Arithmetic folds implement local identities such as add/sub cancellation, zero add/sub, double neg/log-exp/exp-log/conj, multiply by one, divide by one, and NaN propagation for constant division.

## Dependencies
The file depends on Arith dialect operations, Complex dialect declarations, MLIR builders/types/pattern APIs, and generated op class definitions.

## Integration Points
These folds and patterns are consumed by canonicalization and folding pipelines throughout MLIR. Arith integration is used for bitcasts, constants, fast-math flags, and floating negation.

## Risks
Several folds assume float complex constants and use `FloatAttr` casts in arithmetic identities; integer complex constants are accepted by `ConstantOp` but not all folds handle them. Fast-math `nnan` affects division folding semantics. Bitcast merging must preserve the invariant that complex bitcasts have a complex side.

## Test/build signals
Tests should cover verifier errors, integer and float constants, bitwidth checks, chained bitcast canonicalization with arith, create/re/im folds, algebraic identities, NaN division behavior, and generated op inclusion.
