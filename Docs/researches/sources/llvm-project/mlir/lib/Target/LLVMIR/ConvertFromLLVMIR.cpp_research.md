# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/ConvertFromLLVMIR.cpp

## Purpose
Registers the `import-llvm` translation from LLVM IR text/bitcode source buffers into MLIR modules.

## Important APIs/data structures
`registerFromLLVMIRTranslation`, `TranslateToMLIRRegistration`, and command-line options for expensive warnings, debug record conversion, composite type element dropping, intrinsic preference, and literal struct import.

## Control Flow
The translation parses the source buffer into an LLVM module, verifies it, optionally converts new debug records to old debug intrinsics, then calls `translateLLVMIRToModule` with dialect loading and import options.

## Dependencies
Depends on LLVM IR parser/verifier, MLIR LLVMIR import API, DLTI dialect registration, and all LLVMIR import dialect translations.

## Integration Points
Exposes LLVM import through `mlir-translate` and ensures the DLTI dialect and import interfaces are registered before conversion.

## Risks
The discouraging/testing-only flags can change semantics and performance significantly. Invalid LLVM modules stop before MLIR import, and unsupported intrinsics/metadata depend on import-interface coverage.

## Test/build signals
Tests should cover parse errors, verifier failures, data layout import, debug import options, intrinsic handling modes, and literal versus identified struct import.
