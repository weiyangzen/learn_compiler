# Research: sources/llvm-project/mlir/lib/Conversion/LLVMCommon/MemRefDescriptor.h

## Purpose
This header centralizes field-position constants for LLVM dialect memref descriptor layouts.

## Important APIs/data structures
Ranked descriptor positions are `kAllocatedPtrPosInMemRefDescriptor`, `kAlignedPtrPosInMemRefDescriptor`, `kOffsetPosInMemRefDescriptor`, `kSizePosInMemRefDescriptor`, and `kStridePosInMemRefDescriptor`. Unranked descriptor positions are `kRankInUnrankedMemRefDescriptor` and `kPtrInUnrankedMemRefDescriptor`.

## Control Flow
There is no runtime control flow; the constants are included by descriptor-building code and used to index LLVM struct fields.

## Dependencies
The header is standalone and guarded by `MLIR_LIB_CONVERSION_LLVMCOMMON_MEMREFDESCRIPTOR_H`.

## Integration Points
`MemRefBuilder.cpp` and any helper that packs or unpacks descriptors rely on these constants. They must align with `LLVMTypeConverter::getMemRefDescriptorFields` and `getUnrankedMemRefDescriptorFields`.

## Risks
Changing these values is an ABI-breaking change for all generated memref descriptors. The stride position is the base index of the stride array in the logical unpacked layout; actual packed LLVM structs store sizes and strides as arrays.

## Test/build signals
Descriptor layout tests should confirm emitted field order for ranked and unranked memrefs. Compile success confirms the constants remain visible to builder implementation files.
