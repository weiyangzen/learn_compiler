# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tensor/IR/TensorInferTypeOpInterfaceImpl.h

## Purpose
This header declares registration for external InferType interface models for Tensor dialect operations, specifically shape reification interfaces for reshape-like tensor ops.

## Important APIs and Data Structures
The public API is `tensor::registerInferTypeOpInterfaceExternalModels(DialectRegistry &registry)`. The comments state it currently registers `ReifyRankedShapedTypeOpInterface` for `tensor.collapse_shape` and `tensor.expand_shape`.

## Control Flow
Clients call the registration function on a dialect registry. The implementation attaches external interface models so Tensor reshape ops can reify ranked shaped result information.

## Dependencies
The header includes `mlir/IR/Dialect.h` for `DialectRegistry`. It intentionally avoids directly depending on Affine dialect implementation details in the core Tensor IR header.

## Integration Points
This file breaks a dependency cycle: the interface implementation depends on `affine.apply`, while Affine already depends on Tensor ops. Moving the interface models into a separate library lets tools opt into the models without making TensorOps depend directly on AffineOps.

## Risks
Tools that need shape reification for `tensor.collapse_shape` or `tensor.expand_shape` must register these external models. Otherwise, generic interface-based rewrites may not see the expected `ReifyRankedShapedTypeOpInterface` implementation. The separate-library pattern can hide missing link or registration dependencies until runtime.

## Test and Build Signals
Tests should verify that, after registration, collapse/expand shape ops answer `ReifyRankedShapedTypeOpInterface` queries. Build signals include successful compilation/linking of the external model implementation without reintroducing the TensorOps-to-AffineOps dependency cycle.
