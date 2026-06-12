# Research: sources/llvm-project/mlir/lib/Conversion/BufferizationToMemRef/BufferizationToMemRef.cpp

## Purpose
Lowers remaining Bufferization dialect operations, primarily `bufferization.clone` and deallocation helpers, into MemRef/SCF/Arith/Func operations.

## Important APIs/data structures
`CloneOpConversion` rewrites `bufferization::CloneOp` to `memref.alloc` plus `memref.copy`, with special logic for unranked memrefs. `BufferizationToMemRefPass` owns pass execution. `bufferization::DeallocHelperMap` tracks generated deallocation library helper functions per symbol table operation.

## Control Flow
The pass accepts only `builtin.module` or function-like roots. For modules, it walks `bufferization.dealloc` operations and creates helper functions for multi-memref dealloc cases. It then registers clone conversion and `populateBufferizationDeallocLoweringPattern`, marks MemRef/Arith/SCF/Func legal and Bufferization illegal, and applies partial conversion.

## Dependencies
Uses Bufferization dialect and transforms, MemRef, SCF, Func, Arith, builtin type utilities, symbol tables, and dialect conversion.

## Integration Points
Runs after bufferization has produced memref values but before lowerings that require no Bufferization dialect. The dealloc helper function builder integrates with symbol-table operations, typically modules.

## Risks
The clone lowering always allocates, so layouts that cannot be cast from an identity-layout allocation fail. It does not solve memory leaks by itself. Unranked clones allocate a 1-D buffer and reshape through a stack-allocated shape buffer, so rank/shape correctness is critical.

## Test/build signals
Tests should cover ranked dynamic shapes, unranked memrefs, non-identity result layouts, clone copy emission, dealloc helper creation for multiple memrefs, and rejection of invalid pass roots.
