# Research: sources/llvm-project/mlir/lib/Conversion/LLVMCommon/MemRefBuilder.cpp

## Purpose
This file implements helper builders for ranked and unranked memref descriptors in LLVM dialect form.

## Important APIs/data structures
Main classes are `MemRefDescriptor`, `MemRefDescriptorView`, and `UnrankedMemRefDescriptor`. They expose `poison`, `fromStaticShape`, field getters/setters, `bufferPtr`, `pack`, `unpack`, descriptor-size computation, and unranked field pointer helpers.

## Control Flow
Ranked descriptors are LLVM structs containing allocated pointer, aligned pointer, offset, sizes array, and strides array. Builder methods emit `llvm.extractvalue`, `llvm.insertvalue`, constants, `llvm.gep`, loads, stores, and allocas to populate or inspect descriptors. Unranked descriptors store rank and a pointer to a dynamically sized ranked descriptor representation; helper methods compute descriptor allocation size from rank, pointer width, and index width, then access allocated/aligned/offset/size/stride fields through pointer arithmetic.

## Dependencies
It depends on `MemRefDescriptor.h` field positions, `StructBuilder`, `LLVMTypeConverter`, LLVM dialect ops/types, builders, and math helpers.

## Integration Points
`LLVMTypeConverter` uses these helpers for materializations, operand promotion, and memref-to-bare-pointer paths. LLVM conversion patterns use descriptors for memref loads, stores, allocation, and function ABI lowering.

## Risks
Field order is ABI-sensitive and must match `TypeConverter.cpp`. Unranked descriptor size computation assumes dense packing and has a TODO about data-layout padding. Dynamic offset/stride access must use correct pointer element type and address space.

## Test/build signals
Tests should exercise ranked descriptor pack/unpack, static shape construction, nonzero offsets, unranked descriptor copy/access, pointer address spaces, and generated LLVM IR field order.
