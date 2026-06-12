# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/TransformOps/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRTensorTransformOps` dialect library. It builds the Tensor transform dialect extension implementation that exposes Tensor-specific transform ops and pattern-population hooks.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRTensorTransformOps ...)` declares the library target.
- Source file: `TensorTransformOps.cpp`.
- Generated dependency: `MLIRTensorTransformOpsIncGen`.
- Public link libraries include affine, IR, SCF, Tensor dialect, Tensor transforms, Tensor utils, and Transform dialect.

## Control flow

CMake creates one MLIR dialect library, associates the Tensor transform headers directory, waits on generated TableGen output, and links the libraries needed by `TensorTransformOps.cpp`.

## Dependencies

The direct dependencies are `MLIRAffineDialect`, `MLIRIR`, `MLIRSCFDialect`, `MLIRTensorDialect`, `MLIRTensorTransforms`, `MLIRTensorUtils`, and `MLIRTransformDialect`. The generated `.inc` files must exist before compilation.

## Integration points

- This target packages the transform extension registered by `tensor::registerTransformDialectExtension`.
- It links `MLIRTensorTransforms` because transform ops populate Tensor rewrite patterns.
- It links `MLIRTensorUtils` because transform ops use Tensor utility predicates and independence-building helpers.

## Risks

- Missing `MLIRTensorTransformOpsIncGen` would break generated op class/list inclusion.
- Omitting `MLIRTensorTransforms` would leave pattern-populating transform ops unresolved.
- Omitting SCF or Affine would break transform ops that inspect loops or declare generated dialects.

## Test/build signals

The main signal is successful configuration and compilation of the `MLIRTensorTransformOps` target. Runtime test signals are transform dialect tests that instantiate Tensor transform ops, load the extension, and apply Tensor rewrite patterns.
