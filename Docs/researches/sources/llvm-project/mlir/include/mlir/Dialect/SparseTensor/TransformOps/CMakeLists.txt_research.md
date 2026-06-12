# Research: sources/llvm-project/mlir/include/mlir/Dialect/SparseTensor/TransformOps/CMakeLists.txt

## Purpose
This CMake file declares TableGen generation for SparseTensor transform dialect operation headers and definitions.

## Important APIs and Data Structures
The build sets `LLVM_TARGET_DEFINITIONS` to `SparseTensorTransformOps.td`. It generates `SparseTensorTransformOps.h.inc` with `-gen-op-decls` and `SparseTensorTransformOps.cpp.inc` with `-gen-op-defs`. The target name is `MLIRSparseTensorTransformOpsIncGen`.

## Control Flow
CMake configures TableGen inputs, emits declaration and definition include files, and registers a generated include target that downstream libraries can depend on.

## Dependencies
The file depends on MLIR CMake macros `mlir_tablegen` and `add_mlir_dialect_tablegen_target`, and on the sibling `SparseTensorTransformOps.td` source.

## Integration Points
`SparseTensorTransformOps.h` includes the generated `.h.inc`, and the corresponding implementation library includes the `.cpp.inc`. Build targets that compile sparse tensor transform ops should depend on `MLIRSparseTensorTransformOpsIncGen`.

## Risks
If the generated target is not listed as a dependency by implementation libraries, parallel builds may fail due to missing `.inc` files. Any rename of the TableGen file or generated include names must be reflected in both this CMake file and the C++ headers/sources.

## Test and Build Signals
The primary signal is successful generation of both transform op include files during a clean parallel build. Parser/verifier tests for sparse tensor transform ops validate that generated declarations and definitions are wired into the transform dialect extension.
