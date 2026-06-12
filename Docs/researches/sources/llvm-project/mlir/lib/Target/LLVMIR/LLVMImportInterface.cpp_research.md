# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/LLVMImportInterface.cpp

## Purpose

This file implements intrinsic import dispatch for `LLVMImportInterface`. It converts LLVM intrinsic calls either through a registered dialect-specific importer or through a generic `llvm.call_intrinsic` operation when no specialized importer is available or when unregistered-only mode is requested.

## Important APIs/data structures

- `LLVMImportInterface::convertIntrinsic` is the main dispatch entry point.
- `LLVMImportInterface::convertUnregisteredIntrinsic` creates a generic `CallIntrinsicOp`.
- `intrinsicToDialect` maps LLVM intrinsic IDs to dialects that provide specialized import support.
- `LLVM::ModuleImport` supplies operand conversion, type conversion, location translation, fastmath conversion, and value/result mapping.

## Control Flow

`convertIntrinsic` asserts that the LLVM call has a real intrinsic ID. Unless the importer is configured to prefer generic unregistered intrinsics, it looks up a dialect for the intrinsic ID. If no specialized dialect is found, it calls `convertUnregisteredIntrinsic`. Otherwise it retrieves the dialect interface and delegates conversion.

The generic path collects call arguments and operand bundles, asks `ModuleImport::convertIntrinsicArguments` to convert operands without requiring bundles and without immediate-argument extraction, converts the result type, creates a `CallIntrinsicOp`, transfers fastmath and argument/result attributes, and updates the importer's value map or no-result map.

## Dependencies

The file depends on `LLVMImportInterface.h` and `ModuleImport.h`. It relies on LLVM `CallInst` APIs for called function names, intrinsic IDs, arguments, and operand bundles, plus MLIR LLVM dialect operations such as `CallIntrinsicOp` and `LLVMVoidType`.

## Integration Points

`ModuleImport::convertIntrinsic` calls this interface while translating LLVM IR instructions. Dialect import interfaces register specialized intrinsic coverage, while this file provides the fallback that keeps unknown intrinsics representable in MLIR as generic LLVM dialect intrinsic calls.

## Risks

The generic fallback expects at most one result. If a future generic intrinsic representation supports multiple results, this code would need updating. Operand bundles are collected but not required in the unregistered path, so bundle-sensitive intrinsics need specialized import. The conversion assumes the called function name is the intrinsic name to preserve.

## Test/build signals

Tests should cover specialized intrinsic dispatch, forced unregistered-intrinsic mode, generic intrinsic import with and without void result, fastmath preservation, argument/result attributes, and rejection of impossible multi-result generic intrinsic imports.
