# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tensor/Transforms/BufferizableOpInterfaceImpl.h

## Purpose
This header declares registration of Tensor dialect external models for `BufferizableOpInterface`. These models describe how Tensor ops participate in MLIR bufferization.

## Important APIs and Data Structures
The only public function is `void registerBufferizableOpInterfaceExternalModels(DialectRegistry &registry)`. It mutates a dialect registry by attaching bufferization models to Tensor operations.

## Control Flow
Bufferization-capable tools call the registration function during context setup. When one-shot or dialect conversion bufferization analyzes Tensor ops, it dispatches through the registered external interface models.

## Dependencies
The header only forward-declares `DialectRegistry`, keeping the API lightweight. The implementation must link against Tensor ops and bufferization interfaces.

## Integration Points
This is a key integration point between Tensor IR and bufferization passes. Ops such as tensor subset operations, tensor creation, and tensor mutation-like insertions depend on these models to lower to memref or buffer semantics.

## Risks
Missing registration can make bufferization reject otherwise valid Tensor IR or use less precise defaults. Interface model changes can affect aliasing, reads/writes, allocation, and in-place decisions across downstream pipelines.

## Test and Build Signals
Build signals include successful linkage of the external model implementation. Test signals should include bufferization of Tensor-heavy IR and checks for aliasing/in-place behavior around extract/insert slice and tensor allocation ops.
