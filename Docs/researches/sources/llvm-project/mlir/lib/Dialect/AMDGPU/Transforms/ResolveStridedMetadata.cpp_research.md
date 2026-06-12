# Research: sources/llvm-project/mlir/lib/Dialect/AMDGPU/Transforms/ResolveStridedMetadata.cpp

## Purpose
Resolves `memref.extract_strided_metadata` applied to AMDGPU `FatRawBufferCastOp` so later passes can reason about the original source metadata.

## Important APIs/data structures
Entry points are `populateAmdgpuResolveStridedMetadataPatterns` and `AmdgpuResolveStridedMetadataPass::runOnOperation`. The main pattern is `ExtractStridedMetadataOnFatRawBufferCastFolder`.

## Control Flow
The pattern matches extract-strided-metadata whose source is a `FatRawBufferCastOp`. It creates metadata extraction on the cast source, builds replacement results for base buffer, offset, sizes, and strides, uses zero offset when the cast resets offset, and rewrites the original metadata op. The pass applies this greedily.

## Dependencies
Depends on AMDGPU dialect, MemRef dialect, Arith constants, generated AMDGPU pass declarations, and greedy rewrite driver.

## Integration Points
Works with `FatRawBufferCastOp` defined in AMDGPU IR and with memref metadata consumers such as masked-load lowering and memref canonicalization.

## Risks
Replacement result ordering must match `memref.extract_strided_metadata`. Base-buffer type mismatches require `memref.reinterpret_cast`; incorrect handling can produce invalid metadata. The pattern only handles direct defining casts.

## Test/build signals
Tests should cover reset-offset and preserve-offset cases, base buffer used or unused, identical versus reinterpret-cast base types, and greedy pass convergence.
