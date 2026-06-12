# Research: sources/llvm-project/mlir/include/mlir/InitAllTranslations.h

## Purpose
Declares and defines aggregate registration for MLIR translations to and from external formats.

## Important APIs and Data Structures
Individual APIs include `registerFromLLVMIRTranslation`, `registerFromSPIRVTranslation`, `registerFromWasmTranslation`, `registerToCppTranslation`, `registerToLLVMIRTranslation`, `registerToSPIRVTranslation`, `registerIRDLToCppTranslation`, and `smt::registerExportSMTLIBTranslation`. `registerAllTranslations()` is an inline one-time aggregate wrapper.

## Control Flow
`registerAllTranslations` uses a function-local static initialized by a lambda. The lambda invokes each individual registration routine once and returns true; later calls only read the initialized flag.

## Dependencies
Includes `mlir/Target/IRDLToCpp/TranslationRegistration.h` and relies on registration implementations for LLVM IR, SPIR-V, Wasm, C++, and SMT-LIB translations.

## Integration Points
Tools call this before creating `MLIRContext` when they expect all translations to be automatically discoverable by the context or global translation registry.

## Risks
The header-level inline function creates a broad dependency surface. Order matters because comments require calling it before context creation for automatic availability.

## Test and Build Signals
Tests should call `registerAllTranslations` repeatedly, verify idempotence, and exercise representative import/export lookup. Build signal is linkage of all individual translation registration functions.
