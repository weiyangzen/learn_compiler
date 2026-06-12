# Research: sources/llvm-project/mlir/include/mlir/Dialect/SparseTensor/TransformOps/SparseTensorTransformOps.h

## Purpose
This header exposes sparse tensor transform dialect operations and the registration hook for the sparse tensor transform dialect extension.

## Important APIs and Data Structures
The file declares `sparse_tensor::registerTransformDialectExtension(DialectRegistry &registry)`. It forward-declares `transform::TransformHandleTypeInterface` and includes the generated operation classes through `SparseTensorTransformOps.h.inc` with `GET_OP_CLASSES`.

## Control Flow
Consumers include this header to get generated op class declarations and call the registration function to add sparse tensor transform extension models/ops to a `DialectRegistry`.

## Dependencies
The header depends on Transform dialect attributes, the Transform dialect itself, transform match and transform interfaces, `OpImplementation`, and `RegionKindInterface`. It also depends on generated TableGen output from `SparseTensorTransformOps.td`.

## Integration Points
This is the C++ entry point for sparse tensor-specific transform ops, especially tools or pipelines that register transform dialect extensions. The declared registration function connects sparse tensor matching functionality to MLIR transform scripts.

## Risks
The header is generated-code sensitive: the `.h.inc` must be produced before compilation. The extension must be explicitly registered by tools that want the ops; including the header alone is not enough.

## Test and Build Signals
Build signals include successful generation and inclusion of `SparseTensorTransformOps.h.inc`. Runtime/tool tests should confirm the transform extension registers and that sparse tensor transform ops parse, verify, and apply as expected.
