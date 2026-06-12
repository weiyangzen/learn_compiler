# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/BufferizableOpInterfaceImpl.cpp

## Purpose

`BufferizableOpInterfaceImpl.cpp` registers external `BufferizableOpInterface` models for selected sparse tensor operations. These models provide analysis information while deliberately rejecting direct bufferization, because sparse tensor ops are expected to be bufferized by the sparsifier pipeline.

## Important APIs/data structures

- `SparseBufferizableOpInterfaceExternalModel` is the common base that emits an error from `bufferize()`.
- Interface models cover `ConcatenateOp`, `ConvertOp`, `LoadOp`, `NewOp`, `AssembleOp`, `DisassembleOp`, `ForeachOp`, `NumberOfEntriesOp`, `ToCoordinatesBufferOp`, `ToCoordinatesOp`, `ToPositionsOp`, and `ToValuesOp`.
- Methods describe allocation behavior, memory reads/writes, aliasing values, writability, buffer relations, result write behavior, and analysis verification.
- `registerBufferizableOpInterfaceExternalModels(DialectRegistry &registry)` attaches all models as a sparse tensor dialect registry extension.

## Control Flow

When the sparse tensor dialect is loaded with this registry extension, each listed op receives an external interface model. One-shot bufferization analysis can query reads, writes, allocations, and aliases. If actual bufferization attempts to lower one of these ops through the generic path, the shared base emits an error stating that sparse tensor ops must be bufferized with the sparsifier.

Most ops are modeled as reading their tensor operands and not writing them. `AssembleOp` aliases its result with input storage fields and reports no allocation. `DisassembleOp` reads the sparse tensor operand, writes into output operands, and aliases outputs to returned tensors. `ForeachOp` rejects tensor results in `verifyAnalysis()`.

## Dependencies

The file depends on the sparse tensor bufferizable interface registration header, MLIR bufferization interfaces, sparse tensor IR ops, operation support, and pattern matching support.

## Integration Points

`SparseTensorDialect::initialize()` declares promised bufferization interfaces for the same operation family. This file fulfills those promises when transform or pipeline setup calls the registration helper. The sparsifier pipeline uses bufferization analysis while relying on sparse-specific conversion passes for actual lowering.

## Risks

Incorrect alias/read/write modeling can mislead bufferization analysis even though actual bufferization is rejected here. `ForeachOp` tensor results are explicitly unsupported; allowing them elsewhere without updating this model would be unsafe. The promised-interface list in dialect initialization and the attach list here must remain synchronized.

## Test/build signals

Signals include one-shot bufferization analysis tests involving sparse tensor ops, tests that generic bufferization rejects direct sparse op bufferization, aliasing tests for assemble/disassemble, and compilation with promised interfaces resolved.
