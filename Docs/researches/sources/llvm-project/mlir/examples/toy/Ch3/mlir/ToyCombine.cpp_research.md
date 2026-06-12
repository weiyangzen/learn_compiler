# Research: sources/llvm-project/mlir/examples/toy/Ch3/mlir/ToyCombine.cpp

## Purpose
Implements Ch3 Toy high-level canonicalization patterns. It combines generated declarative rewrite rules with a handwritten C++ pattern for redundant transposes.

## Important APIs/Data Structures
- Includes generated `ToyCombine.inc` inside an anonymous namespace for DRR patterns from `ToyCombine.td`.
- Defines `SimplifyRedundantTranspose : OpRewritePattern<TransposeOp>`.
- Implements `TransposeOp::getCanonicalizationPatterns()` to register the C++ transpose pattern.
- Implements `ReshapeOp::getCanonicalizationPatterns()` to register DRR-generated reshape patterns.

## Control Flow
When MLIR's canonicalizer visits `toy.transpose`, the C++ pattern checks whether its input is defined by another `toy.transpose`; if so, it replaces the outer op with the inner input. For `toy.reshape`, registered generated patterns fold reshape-of-reshape, reshape-of-constant, and no-op reshape cases.

## Dependencies
Depends on MLIR pattern-rewrite infrastructure, MLIR values/context, Toy dialect operation classes, and generated `ToyCombine.inc` from TableGen.

## Integration Points
The Ch3 driver's `-opt` flag runs the canonicalizer over `toy.func`, which discovers these patterns through operation canonicalizer hooks declared in `Ops.td`.

## Risks
Patterns assume Toy operation semantics are correct and side-effect-free. The transpose pattern only handles direct defining-op chains and does not reason through aliases or casts. DRR-generated classes must match names emitted from `ToyCombine.td`.

## Test/Build Signals
Build signal is successful generation of `ToyCombine.inc` and compilation of this file. Runtime signals include `transpose(transpose(x))` folding to `x`, nested reshapes collapsing, constant reshapes folding, and identical-type reshapes being removed under `toyc-ch3 -opt`.
