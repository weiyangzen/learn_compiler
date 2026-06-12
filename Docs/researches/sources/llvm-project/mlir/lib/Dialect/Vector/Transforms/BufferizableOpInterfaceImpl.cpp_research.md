# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/BufferizableOpInterfaceImpl.cpp

## Purpose
This file registers external `BufferizableOpInterface` models for selected Vector dialect ops. It teaches one-shot bufferization how to rewrite tensor-based vector transfers, gather/scatter, `vector.mask`, and `vector.yield` into memref-based forms.

## Important APIs/data structures
- `TransferReadOpInterface` models memory reads and replaces tensor-base `vector.transfer_read` with a memref-base op.
- `TransferWriteOpInterface` inherits destination-style defaults and detects full overwrite cases that avoid a read.
- `ScatterOpInterface` models both read and write behavior and aliases its base with its result.
- `GatherOpInterface` is read-only and produces no aliasing result.
- `MaskOpInterface` rewrites yielded tensor results and moves the mask region into a new `vector.mask`.
- `YieldOpInterface` forces in-place bufferization for yielded values and converts tensor operands to buffers.
- `registerBufferizableOpInterfaceExternalModels` attaches all external models to `VectorDialect`.

## Control Flow
Each interface implements bufferization queries first, then a `bufferize` method that obtains buffers with `getBuffer`, creates a replacement Vector op with memref operands, and replaces old tensor results with bufferized values. `MaskOpInterface` has extra control flow to drop yield operands that no longer correspond to new mask results and to reject out-of-place body bufferization through `AllocTensorOp` detection.

## Dependencies
The file depends on bufferization IR/interfaces, destination-style bufferization helpers, Vector IR, and core MLIR dialect registration APIs.

## Integration Points
These external models are activated through dialect registry extension, so bufferization pipelines can handle Vector ops without modifying the Vector op definitions directly. They integrate with `vector.transfer_read/write`, `vector.gather/scatter`, `vector.mask`, and `vector.yield` semantics.

## Risks
`vector.mask` bufferization is constrained: yielding allocs from its region is rejected because out-of-place bufferization would leak or be unsupported. Full-overwrite detection for transfer writes relies on static shape, zero offsets, no mask, and vector dimensions covering the destination; missing a case may cause unnecessary reads, while over-accepting would be incorrect. Tensor-only assertions mean these models must be invoked in expected contexts.

## Test/build signals
Bufferization tests should cover transfer read/write on tensors, scatter aliasing, gather read-only behavior, masked bodies, and yield conversion. Build success requires bufferization and Vector dialect libraries to be available.
