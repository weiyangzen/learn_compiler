# Research: sources/llvm-project/mlir/include/mlir/Dialect/SparseTensor/CMakeLists.txt

## Purpose
Top-level CMake configuration for SparseTensor dialect include subdirectories, dialect generation, and documentation.

## Important APIs/data structures
- Adds `IR`, `TransformOps`, and `Transforms` subdirectories.
- `add_mlir_dialect(SparseTensorOps sparse_tensor)` creates dialect generation targets.
- `add_mlir_doc(SparseTensorOps SparseTensorOps Dialects/ -gen-dialect-doc)` emits dialect docs.

## Control flow
CMake descends into SparseTensor subdirectories and configures dialect op/doc generation.

## Dependencies
Depends on MLIR CMake dialect/doc macros and SparseTensor subdirectory definitions.

## Integration points
Coordinates SparseTensor IR, transform ops, and transform pass include generation for the dialect.

## Risks
Missing subdirectory inclusion removes generated declarations for a dialect component. Dialect target names must match generated include expectations.

## Test/build signals
Successful configuration and generation of SparseTensor dialect docs and subtargets validates this file.
