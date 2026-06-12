# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/IR/BufferizationDialect.cpp

## Purpose
Initializes the Bufferization dialect, registers generated operations, attaches inliner/type interfaces, and verifies dialect-specific attributes.

## Important APIs/data structures
Important components are `BufferizationDialect::initialize`, `BufferizationInlinerInterface`, `BuiltinTensorExternalModel`, `BuiltinMemRefExternalModel`, `verifyRegionArgAttribute`, and `verifyOperationAttribute`. The file includes generated dialect definitions from `BufferizationOpsDialect.cpp.inc`.

## Control Flow
Initialization adds all generated ops, installs an inliner interface that always permits bufferization ops to inline, and attaches `TensorLikeType` external models to ranked/unranked tensor types plus `BufferLikeType` models to ranked/unranked memref types. Region-argument verification accepts `bufferization.writable`, `bufferization.buffer_access`, and `bufferization.buffer_layout` only with expected attribute types and function-like operation placement. Operation-attribute verification accepts `bufferization.manual_deallocation` only on ops with allocate or free effects.

## Dependencies
Uses Affine, Bufferization IR/type interfaces, MemRef, Tensor, builtin types, FunctionInterfaces, and inlining utilities.

## Integration Points
This file makes builtin tensors and memrefs participate in bufferization without changing the builtin dialect. It also enforces attribute contracts consumed by function boundary bufferization and ownership-based deallocation.

## Risks
Type interface attachment happens during dialect initialization, so contexts that do not load the dialect cannot rely on these external models. Attribute verification is strict and can reject IR from older or custom producers.

## Test/build signals
Build depends on generated op dialect includes. Tests should cover dialect loading, inlining legality, tensor/memref type interface queries, valid/invalid region arg attributes, and invalid manual-deallocation attributes.
