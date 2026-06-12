# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/BufferizableOpInterfaceImpl.cpp

## Purpose

`BufferizableOpInterfaceImpl.cpp` registers external `BufferizableOpInterface` models for Linalg ops. It teaches MLIR bufferization how destination-style Linalg tensor ops, `linalg.softmax`, `linalg.pack`, and `linalg.unpack` read operands, write destination operands, and rewrite tensor operations into buffer/memref operations.

The file is deliberately an interface-registration unit rather than a pass. Its exported entry point extends `LinalgDialect` with bufferization behavior used by the wider bufferization pipeline.

## Important APIs/data structures

- `bufferizeDestinationStyleOpInterface()` is the generic conversion for tensor-only `DestinationStyleOpInterface` ops. It gathers buffers for inputs and init operands, clones the operation with memref/scalar operands and no tensor results, splices the original region into the clone, and replaces tensor results with destination buffers.
- `LinalgOpInterface<OpTy>` is the external model attached to generated Linalg structured ops. It implements memory read/write queries, elementwise access detection, and delegates actual rewriting to `bufferizeDestinationStyleOpInterface`.
- `LinalgOpInterfaceHelper<Ops...>` expands over the generated Linalg structured op list and attaches `LinalgOpInterface` one op at a time.
- `SoftmaxOpInterface` handles `linalg.softmax` specially: input is read, output is not read, and bufferization creates a result-less `SoftmaxOp` over input/output buffers.
- `PackOpInterface` and `UnPackOpInterface` bufferize `linalg.pack` and `linalg.unpack` by replacing tensor source/destination operands with buffers while preserving tiling operands and attributes.
- `registerBufferizableOpInterfaceExternalModels()` is the public registration hook.

## Control Flow

Registration happens through `DialectRegistry::addExtension`. When `LinalgDialect` is loaded, the extension attaches models to all generated structured ops plus `SoftmaxOp`, `PackOp`, and `UnPackOp`.

For generic destination-style Linalg ops, bufferization first rejects already-bufferized ops as a no-op and rejects mixed tensor/buffer semantics. It then maps each DPS input to either the scalar value itself or a buffer from `getBuffer()`. Each tensor result is associated with its tied init operand and that init is also bufferized. The new operation is created with the buffer operands and an empty result type list, the original region body is moved into the new op, and `replaceOpWithBufferizedValues` wires uses to the output buffers.

Memory analysis reports that a Linalg operand is read only if the payload uses that operand's block argument, and that DPS init operands are writes. Elementwise access is reported only for non-sparse, all-parallel ops whose relevant tensor/memref indexing maps are identity.

The pack/unpack models are stricter: they assert tensor semantics, reject mixed semantics, bufferize source and destination, append optional padding and tile operands as needed, create result-less pack/unpack ops, and replace the original tensor result with the destination buffer.

## Dependencies

- Bufferization interfaces and helpers: `BufferizableOpInterface`, `DstBufferizableOpInterfaceImpl`, `getBuffer`, `replaceOpWithBufferizedValues`, `AnalysisState`, and `BufferizationState`.
- Linalg IR and generated structured op list from `LinalgStructuredOps.cpp.inc`.
- `DestinationStyleOpInterface` for DPS operand/result relationships.
- SparseTensor dialect query `sparse_tensor::hasAnySparseOperand`, which prevents overclaiming elementwise access.
- Core MLIR IR utilities for dialect registry extensions, region splicing, operation construction, and rewrite insertion guards.

## Integration Points

- The exported `mlir::linalg::registerBufferizableOpInterfaceExternalModels` is called by dialect setup code that wants Linalg ops to participate in one-shot or interface-driven bufferization.
- The attached models feed alias/read/write analysis through `BufferizableOpInterface` and `DstBufferizableOpInterfaceExternalModel`.
- The generic destination-style bufferization path is shared by all generated Linalg structured ops, so changes here affect broad Linalg tensor-to-memref conversion behavior.
- `SoftmaxOp`, `PackOp`, and `UnPackOp` integrate explicitly because their operand layout and read behavior do not fit the generated structured-op helper alone.

## Risks

- `bufferizeDestinationStyleOpInterface` assumes exactly one region and moves the region body into the replacement op. Ops with different region structure would be invalid under this generic path.
- Mixed tensor/buffer semantics are intentionally rejected for most paths; enabling mixed mode elsewhere without updating this file can cause bufferization failures.
- Elementwise access detection is conservative and identity-map-only. It may miss valid cases, while loosening it incorrectly could break alias or conflict analysis.
- Sparse operands disable elementwise access claims because sparse storage access is not necessarily per-element identity.
- Pack/unpack bufferization preserves original attributes and operand ordering manually; changes to those op definitions must keep the operand construction synchronized.

## Test/build signals

- Build coverage comes from the `MLIRLinalgTransforms` library target in the local `CMakeLists.txt`.
- Runtime validation is through MLIR bufferization tests that load the Linalg external models and bufferize `linalg.generic`, named Linalg ops, `linalg.softmax`, `linalg.pack`, and `linalg.unpack`.
- Useful failure signals are emitted diagnostics such as "op does not have pure tensor semantics" and "mixed tensor/buffer semantic op not supported yet".
- Analysis-sensitive tests should cover sparse operands, non-parallel loops, non-identity indexing maps, scalar inputs, and destination operands that are not read by the payload.
