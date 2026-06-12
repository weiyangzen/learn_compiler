# Research: sources/llvm-project/mlir/lib/Conversion/UBToSPIRV/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRUBToSPIRV` conversion library for lowering UB dialect operations to SPIR-V dialect operations.

## Important APIs/data structures
The build rule uses `add_mlir_conversion_library` with `UBToSPIRV.cpp`, generated pass dependency `MLIRConversionPassIncGen`, and LLVM component `Core`.

## Control Flow
CMake creates a public conversion library target and links SPIR-V conversion support, SPIR-V dialect, and UB dialect.

## Dependencies
Public link dependencies are `MLIRSPIRVConversion`, `MLIRSPIRVDialect`, and `MLIRUBDialect`.

## Integration Points
The target provides the UB-to-SPIR-V conversion pass and pattern population API used by SPIR-V lowering pipelines.

## Risks
SPIR-V legality depends on target environment attributes; build linkage alone does not guarantee all UB-containing IR can convert under every target environment.

## Test/build signals
Successful build of `MLIRUBToSPIRV` is the baseline signal. Tests should check conversion under default and explicit SPIR-V target environments.
