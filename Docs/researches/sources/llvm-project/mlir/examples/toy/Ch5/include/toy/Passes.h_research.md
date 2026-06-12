# Research: sources/llvm-project/mlir/examples/toy/Ch5/include/toy/Passes.h

## Purpose
Declares factory functions for Chapter 5 Toy compiler passes.

## Important APIs/data structures
The public APIs are `mlir::toy::createShapeInferencePass()` and `mlir::toy::createLowerToAffinePass()`, both returning `std::unique_ptr<mlir::Pass>`.

## Control flow
This header has no runtime control flow. Implementations live in `ShapeInferencePass.cpp` and `LowerToAffineLoops.cpp`.

## Dependencies
Depends only on `<memory>` and a forward declaration of `mlir::Pass`.

## Integration points
Included by `toyc.cpp` to build the optimization/lowering pipeline and by the pass implementation files to match declarations.

## Risks
The comment still says `Affine` and `Std`; the actual lowering uses affine, arith, func, memref, and builtin dialects. API consumers must register dependent dialects through the pass infrastructure.

## Test/build signals
Compilation validates declaration/definition agreement. Runtime signals are successful pass-manager construction for `-emit=mlir -opt` and `-emit=mlir-affine`.
