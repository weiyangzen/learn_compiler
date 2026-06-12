# Research: sources/llvm-project/mlir/examples/toy/Ch6/mlir/ToyCombine.cpp

## Purpose
Registers high-level Toy canonicalization patterns for chapter 6. It combines hand-written C++ rewriting for redundant transpose with TableGen-generated DRR reshape optimizations.

## Important APIs/Data Structures
Includes generated `ToyCombine.inc`. Defines `SimplifyRedundantTranspose`, an `OpRewritePattern<TransposeOp>`, and implements `TransposeOp::getCanonicalizationPatterns` and `ReshapeOp::getCanonicalizationPatterns`.

## Control Flow
When the canonicalizer visits a `toy.transpose`, the hand-written pattern checks whether its operand is produced by another `toy.transpose`; if so, it replaces the outer transpose with the original inner operand. Reshape canonicalization registers generated patterns for nested reshape, identity reshape, and constant reshape folding.

## Dependencies
Depends on Toy dialect op classes, MLIR pattern rewrite infrastructure, `ToyCombine.inc` generated from `ToyCombine.td`, and the canonicalizer pass in the driver.

## Integration Points
Used by `toyc.cpp` through `createCanonicalizerPass()` in Toy-function optimization pipelines. The generated include is built by the chapter CMake TableGen target.

## Risks
Patterns must stay consistent with op names and builders in `Ops.td`; generated pattern drift causes build failures. The transpose simplification is local and does not inspect side effects, relying on the op being pure.

## Test/Build Signals
Build fails if `ToyCombine.inc` is missing or generated pattern names change. Runtime signals are canonicalizer output differences, especially `transpose(transpose(x)) -> x` and reshape-folding expectations in Toy optimization tests.
