# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tensor/IR/CMakeLists.txt

## Purpose
This CMake file declares TableGen/documentation generation for the Tensor dialect IR operations.

## Important APIs and Data Structures
`add_mlir_dialect(TensorOps tensor)` generates Tensor dialect operation and dialect include files using the usual MLIR dialect naming conventions. `add_mlir_doc(TensorOps TensorOps Dialects/ -gen-dialect-doc)` generates Tensor dialect documentation.

## Control Flow
CMake registers the Tensor dialect TableGen target and documentation target. Generated files are later included by `Tensor.h`.

## Dependencies
The file depends on MLIR CMake macros and the Tensor dialect TableGen files expected by `add_mlir_dialect`, especially `TensorOps.td` and base definitions.

## Integration Points
`Tensor.h` includes generated files such as `TensorOpsDialect.h.inc` and `TensorOps.h.inc`, which are produced through this CMake setup. Documentation builds consume the dialect doc target.

## Risks
Generated include names must stay consistent with includes in `Tensor.h`. Downstream libraries must depend on the generated Tensor dialect target for reliable parallel builds.

## Test and Build Signals
Clean builds should produce Tensor operation/dialect headers and docs. Parser, verifier, and canonicalizer tests for Tensor ops validate the generated IR classes.
