# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/TransformOps/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRSparseTensorTransformOps` library, which contains sparse tensor transform dialect extension operations and their registration.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRSparseTensorTransformOps ...)` creates the build target.
- `SparseTensorTransformOps.cpp` is the only source.
- `DEPENDS MLIRSparseTensorTransformOpsIncGen` ensures generated transform op definitions are available.
- Public link libraries include MLIR IR, sparse tensor dialect, linalg transform ops, parser, side-effect interfaces, transform dialect, and transform dialect utilities.

## Control Flow

CMake arranges generated code dependencies before compiling the implementation. The target links the sparse tensor transform extension implementation against both the payload dialect and transform dialect infrastructure.

## Dependencies

The target depends on generated sparse tensor transform op include files and MLIR transform-related libraries. It also links `MLIRParser`, which is commonly needed for transform dialect assembly parsing support.

## Integration Points

Clients that want sparse tensor transform dialect extensions link this library and call the registration function implemented in `SparseTensorTransformOps.cpp`. The target complements the include-side transform op declarations and generated ODS artifacts.

## Risks

Generated-code dependency drift is the main build risk. If new transform ops require additional dialects or interfaces but the link list is not updated, component builds can fail or extensions may be incomplete at runtime.

## Test/build signals

Signals include successful generation of `MLIRSparseTensorTransformOpsIncGen`, linking of this library, and transform dialect tests that parse and apply sparse tensor transform ops.
