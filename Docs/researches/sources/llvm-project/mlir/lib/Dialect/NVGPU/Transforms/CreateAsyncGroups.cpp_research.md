# Research: sources/llvm-project/mlir/lib/Dialect/NVGPU/Transforms/CreateAsyncGroups.cpp

## Purpose
This file rewrites eligible synchronous global-to-shared vector copies into NVGPU device async copy groups. It recognizes contiguous vector loads feeding contiguous shared-memory stores, replaces them with `nvgpu.device_async_copy`, wraps nearby copies in `nvgpu.device_async_create_group`, waits immediately, and removes the old stores.

## Important APIs/data structures
- `nvgpu::createAsyncGroups(RewriterBase &, Operation *, bool bypassL1)` is the exported entry point.
- `isContiguousXferOp`, `isContiguousStore`, and `isContiguousRead` classify supported vector transfer/load/store operations.
- `TransferMask` captures a supported `vector.create_mask` producer and optional `vector.extract` position.
- `getMaskOp` accepts unmasked reads, direct `vector.create_mask`, and one-level `vector.extract(vector.create_mask)` masks.
- `buildNumReadElements` computes optional source element count for masked reads.
- `resultsInSupportedAsyncCopy` restricts transfer size to 4, 8, or 16 bytes.

## Control Flow
The pass walks the target operation and collects write operations that store a rank-1 vector into shared memory from a contiguous rank-1 read from non-shared memory. It rejects unsupported masks, zero padding for masked reads, unsupported copy byte sizes, and shared-memory sources. It then groups adjacent candidate stores while skipping side-effect-free operations and non-shared reads, emits one async copy per original store, creates and immediately waits on a group token, and erases the original write operations.

## Dependencies
The file depends on arith for mask arithmetic and selects, NVGPU dialect ops/types for async copies, NVGPU transform utilities for generic accessors, vector dialect operations, and builtin MLIR attributes/types.

## Integration Points
The exported `createAsyncGroups` is called by `CreateAsyncGroupsOp` in the NVGPU transform dialect. It also relies on `Utils.cpp` helpers (`getValueStored`, `getMemrefOperand`, `getIndices`) to support memref/vector operation variants uniformly.

## Risks
The grouping logic is conservative and can miss copies separated by meaningful side effects. Mask support is intentionally narrow and assumes a one-dimensional resulting mask. Alignment is only checked by transfer byte size, while the file notes that natural address alignment for `cp.async` remains a TODO. Immediate waits preserve simple semantics but may limit performance unless later pipelining moves waits.

## Test/build signals
Relevant tests should cover transfer-read/write and vector-load/store forms, shared-memory destination filtering, masked read conversion with nonzero padding, bypass-L1 only on 16-byte transfers, grouping behavior across side-effect-free operations, and rejection of unsupported byte sizes or source address spaces.
