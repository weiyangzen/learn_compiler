# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/IR/Bufferization.h

## Purpose
Provides the public C++ include for the Bufferization dialect operations and declares small utility functions for bufferization IR.

## Important APIs/Data Structures
Includes generated dialect/op classes. Declares `populateDynamicDimSizes`, `castOrReallocMemRefValue`, `foldToBufferToTensorPair`, and `populateDeallocOpCanonicalizationPatterns`.

## Control Flow
Clients include this header to create/match bufferization operations. Utility functions help build dynamic memref shape operands, adapt memref values by cast or realloc, fold boundary pairs, and add dealloc canonicalizations.

## Dependencies
It depends on bufferization interfaces, type interfaces, memref/tensor support, pattern matching, and generated Bufferization dialect includes.

## Integration Points
Used by bufferization transforms, canonicalization patterns, and dialect users that need explicit `to_tensor`, `to_buffer`, `alloc_tensor`, `clone`, or `dealloc` operations.

## Risks
Boundary folding must preserve tensor/buffer semantic equivalence. Realloc/cast helpers can change allocation behavior and must respect dynamic dimensions and memory spaces.

## Test/Build Signals
Compilation of Bufferization dialect users, canonicalization tests for `to_buffer`/`to_tensor`, and dealloc canonicalization tests validate it.
