# Research: sources/llvm-project/mlir/include/mlir/Dialect/NVGPU/Transforms/Transforms.h

## Purpose
Declares NVGPU transformation utilities for shared-memory optimization, MMA precision lowering, and async-copy grouping.

## Important APIs/data structures
Key APIs are `optimizeSharedMemoryReadsAndWrites(Operation *, Value)`, enum `MmaSyncF32Lowering`, `populateMmaSyncF32ToTF32Patterns`, and `createAsyncGroups(RewriterBase &, Operation *, bool)`.

## Control flow
Direct helpers mutate IR or populate rewrite patterns. Shared-memory optimization analyzes accesses within a parent operation and rewrites indices. Async grouping scans an operation for suitable vector transfers, converts them to `nvgpu.device_async_copy`, groups consecutive copies, and inserts waits.

## Dependencies
Includes `mlir/IR/Operation.h` and forward-declares `RewriterBase`.

## Integration points
Used by NVGPU passes and transform ops. It interacts with MemRef/Vector memory accesses, NVGPU async copy ops, and MMA lowering to TF32 or TF32x3 sequences.

## Risks
Shared-memory optimization assumes all relevant accesses are inside the parent op and rejects subviews of the target memref. Async conversion is only valid for suitable global-to-shared transfers. TF32 lowering trades precision and performance according to the selected mode.

## Test/build signals
Tests should cover index permutation for bank-conflict reduction, rejection of unsupported subviews, async-copy grouping with waits, and MMA f32 lowering with expected numbers of tensor-core operations.
