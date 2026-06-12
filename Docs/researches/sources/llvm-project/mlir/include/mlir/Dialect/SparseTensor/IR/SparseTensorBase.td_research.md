# Research: sources/llvm-project/mlir/include/mlir/Dialect/SparseTensor/IR/SparseTensorBase.td

## Purpose
Defines base metadata for the `sparse_tensor` dialect and documents the compiler model for sparse tensors and sparsification.

## Important APIs/data structures
- `SparseTensor_Dialect` declares dialect name, namespace `::mlir::sparse_tensor`, default attribute/type parsers and printers, and constant materializer.
- The long description establishes the dialect as a bridge from high-level sparsity-annotated tensor operations to explicit sparse storage schemes.

## Control flow
TableGen uses this dialect definition as the parent for SparseTensor attributes, types, and ops. Runtime control flow is in generated and handwritten implementations, not in this base file.

## Dependencies
Depends only on `mlir/IR/OpBase.td`.

## Integration points
Imported by SparseTensor attribute/type/op TableGen files. The generated dialect declaration is included by `SparseTensor.h`.

## Risks
The dialect description captures broad sparsification assumptions such as iteration lattices and coordinate order; pass implementations must remain aligned with these semantics as new formats are added.

## Test/build signals
Dialect registration, parser/printer round-trips, and constant materialization tests validate generated dialect behavior.
