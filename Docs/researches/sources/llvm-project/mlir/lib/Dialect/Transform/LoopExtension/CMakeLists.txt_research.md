# Research: sources/llvm-project/mlir/lib/Dialect/Transform/LoopExtension/CMakeLists.txt

## Purpose
This build file defines the Transform dialect loop extension library. It compiles loop extension registration and loop operation implementations into `MLIRTransformLoopExtension`.

## Important APIs/data structures
- Uses `add_mlir_dialect_library`.
- Source files are `LoopExtension.cpp` and `LoopExtensionOps.cpp`.
- Generated dependency is `MLIRTransformDialectLoopExtensionOpsIncGen`.
- Public link libraries include `MLIRIR`, `MLIRLoopLikeInterface`, `MLIRTransformDialect`, and `MLIRTransforms`.

## Control flow
- CMake declares the extension library, wires generated op includes, and links the loop-like interface plus transform infrastructure.

## Dependencies
- Generated loop extension op definitions.
- MLIR loop-like interface and transform dialect support.
- MLIR transform utility library for loop invariant code motion utilities.

## Integration points
- Provides the link target for registering loop-specific Transform dialect extension operations.
- Downstream tools need this target when enabling loop extension transforms.

## Risks
- Missing `MLIRLoopLikeInterface` would break operations typed on `LoopLikeOpInterface`.
- Missing `MLIRTransforms` would break loop invariant code motion utility references.

## Test/build signals
- Primary signal is successful build of `MLIRTransformLoopExtension`.
- Behavior tests should link/register the extension and apply loop transform operations to loop-like payload ops.
