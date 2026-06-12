# Research: sources/llvm-project/mlir/lib/Conversion/PtrToLLVM/PtrToLLVM.cpp

## Purpose
Implements conversion patterns and a dialect interface for lowering the Ptr dialect to the LLVM dialect, including pointer arithmetic, memref pointer extraction, metadata extraction, and metadata reconstruction.

## Important APIs/data structures
Pattern classes lower `ptr::FromPtrOp`, `ptr::GetMetadataOp`, `ptr::PtrAddOp`, `ptr::ToPtrOp`, and `ptr::TypeOffsetOp`. `createMemRefMetadataType` builds LLVM literal structs for memref metadata. Public APIs are `ptr::populatePtrToLLVMConversionPatterns` and `ptr::registerConvertPtrToLLVMInterface`.

## Control Flow
The population function adds memory-space attribute conversion, converts `ptr::PtrType` to `LLVM::LLVMPointerType`, converts `ptr::PtrMetadataType` for memrefs to metadata structs, and registers all patterns. `FromPtrOp` builds a memref descriptor from pointer plus metadata. `GetMetadataOp` packages dynamic offset, sizes, strides, and allocated pointer into an LLVM struct. `PtrAddOp` becomes byte-wise LLVM GEP with flag translation. `ToPtrOp` extracts the aligned memref pointer. `TypeOffsetOp` computes sizeof-like offsets with GEP from null and `ptrtoint`.

## Dependencies
Uses ConvertToLLVM interfaces, LLVM common conversion target/pattern/type converter utilities, LLVM dialect ops/types/attrs, Ptr dialect ops, and MLIR type utilities.

## Integration Points
The dialect interface allows generic convert-to-LLVM pipelines to request Ptr patterns through `ConvertToLLVMPatternInterface`. It cooperates with memref descriptor lowering from LLVM common conversion support.

## Risks
Only memref metadata is supported. Metadata struct field order must match extraction and reconstruction. Address spaces rely on conversion of `GenericSpaceAttr` to integer zero. `TypeOffsetOp` has a TODO for data layout, so target-specific size/layout quirks may not be fully represented.

## Test/build signals
Tests should cover static and dynamic memref shape/stride/offset metadata, non-default memory spaces, all `ptradd` flags, pointer extraction from memrefs, and failure cases for unsupported metadata types.
