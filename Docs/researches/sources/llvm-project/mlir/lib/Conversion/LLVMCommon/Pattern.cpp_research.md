# Research: sources/llvm-project/mlir/lib/Conversion/LLVMCommon/Pattern.cpp

## Purpose
This file implements shared pattern utilities for conversions to LLVM dialect, including base pattern helpers, memref size/address calculations, one-to-one rewrites, intrinsic calls, aggregate decomposition/composition, and strided element pointer generation.

## Important APIs/data structures
Key APIs include `ConvertToLLVMPattern` methods, `LLVM::detail::oneToOneRewrite`, `LLVM::detail::intrinsicRewrite`, `LLVM::decomposeValue`, `LLVM::composeValue`, `LLVM::getStridedElementPtr`, and unsupported floating-point checks.

## Control Flow
`ConvertToLLVMPattern` exposes common LLVM types, index constants, memref descriptor sizing, element pointer helpers, and unranked descriptor copying. One-to-one rewrites pack multi-result operations into LLVM structs and extract results afterward. Intrinsic rewrites emit `LLVM::CallIntrinsicOp` and propagate attributes. Decomposition recursively extracts arrays/structs and bitcasts or extends/truncates scalar/vector leaves into fixed-size chunks; composition performs the inverse. Strided element pointer generation canonicalizes the memref base pointer and accumulates index plus stride products before emitting GEP.

## Dependencies
It depends on LLVM common type conversion, LLVM dialect ops/types, function call utilities, affine/builtin attributes, checked arithmetic, and memref descriptor builders.

## Integration Points
Many dialect-specific LLVM conversions inherit from `ConvertToLLVMPattern` or call `LLVM::detail` helpers for generic rewrites and value decomposition.

## Risks
Aggregate decomposition assumes fixed-size leaves unless variably sized scalars are explicitly permitted. Memref sizing assumes normalized layouts. Multi-result packing affects downstream result extraction and ABI expectations.

## Test/build signals
Tests should cover multi-result one-to-one rewrites, intrinsic rewrites, aggregate decompose/compose round trips, memref GEP with static/dynamic strides, unranked descriptor copying, and unsupported floating-point type detection.
