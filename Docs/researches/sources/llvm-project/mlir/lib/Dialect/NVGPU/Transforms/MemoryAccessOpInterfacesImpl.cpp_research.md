# Research: sources/llvm-project/mlir/lib/Dialect/NVGPU/Transforms/MemoryAccessOpInterfacesImpl.cpp

## Purpose
This file attaches memref memory-access external models to selected NVGPU operations. The models let generic memref transformations inspect and update NVGPU indexing in passes such as memref alias folding.

## Important APIs/data structures
- `LdMatrixOpInterface` implements `memref::IndexedAccessOpInterface` for `nvgpu::LdMatrixOp`.
- `DeviceAsyncCopyOpInterface` implements `memref::IndexedMemCopyOpInterface` for `nvgpu::DeviceAsyncCopyOp`.
- `registerMemoryAccessOpInterfacesExternalModels(DialectRegistry &)` registers the external models as an NVGPU dialect extension.

## Control Flow
Registration adds a dialect extension that attaches the two interfaces when an `NVGPUDialect` is loaded. For `LdMatrixOp`, interface methods expose the source memref, indices, accessed vector shape, inbounds status, and in-place update logic. For `DeviceAsyncCopyOp`, interface methods expose source/destination memrefs and indices, and provide an in-place setter for rewritten memrefs and index lists.

## Dependencies
The file depends on `MemoryAccessOpInterfaces`, `NVGPUDialect`, core IR dialect/operation APIs, and `PatternMatch` for `RewriterBase`.

## Integration Points
The external models integrate NVGPU ops with generic memref passes that operate through interfaces instead of direct op knowledge. In particular, index-rewriting and alias-folding passes can update `nvgpu.ldmatrix` and `nvgpu.device_async_copy` operands without owning NVGPU-specific rewrite code.

## Risks
`LdMatrixOpInterface::getAccessedShape` flattens the operation result to element count and intentionally ignores the result's 2D struct-of-vectors artifact; consumers must agree with that interpretation. Both models mutate operations in place, so interface callers must preserve verifier invariants. The registration must happen before interface-based passes run, or the generic passes will not see these NVGPU capabilities.

## Test/build signals
Tests should verify that memref index/alias transformations update `nvgpu.ldmatrix` and `nvgpu.device_async_copy` source/destination indices correctly. Build failures typically indicate missing interface headers or stale op method names after NVGPU dialect changes.
