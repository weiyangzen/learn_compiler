# Research: sources/llvm-project/mlir/lib/Conversion/LLVMCommon/StructBuilder.cpp

## Purpose
This file implements a minimal helper for building and updating LLVM-compatible struct values.

## Important APIs/data structures
The central class is `StructBuilder`, which stores a `Value value` and `Type structType`. It provides `extractPtr` and `setPtr` to emit `LLVM::ExtractValueOp` and `LLVM::InsertValueOp` at a field position.

## Control Flow
Construction validates that the value is non-null and LLVM-compatible. Field extraction returns an extracted value. Field setting replaces the stored aggregate value with a new aggregate containing the inserted field.

## Dependencies
It depends on LLVM dialect ops/types and MLIR builders.

## Integration Points
`MemRefDescriptor` and `UnrankedMemRefDescriptor` inherit or wrap this behavior to manipulate descriptor fields with consistent aggregate-update semantics.

## Risks
The helper does not validate semantic field meaning; callers must pass correct indices and field value types. Because `setPtr` updates the internal aggregate value, callers must use the updated builder object value after each insertion.

## Test/build signals
Tests are indirect through memref descriptor construction. Useful checks include emitted extract/insert positions and chained field updates preserving earlier fields.
