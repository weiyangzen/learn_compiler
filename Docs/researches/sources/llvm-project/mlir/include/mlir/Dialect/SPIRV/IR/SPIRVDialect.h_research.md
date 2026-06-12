# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVDialect.h

## Purpose
Declares the MLIR SPIR-V dialect C++ entry point by including the generated dialect header. It is a small public header used by consumers that need the dialect class.

## Important APIs/Data Structures
The file includes `mlir/IR/Dialect.h`, forward-declares `mlir::spirv::Decoration`, and then includes `mlir/Dialect/SPIRV/IR/SPIRVOpsDialect.h.inc`. The generated include is the primary API surface; this wrapper provides include guards and namespace setup.

## Control Flow
There is no control flow. Compilation flow is: include the MLIR dialect base, make needed forward declarations available, then include the generated dialect declaration.

## Dependencies
The only direct source dependency is `mlir/IR/Dialect.h`. The generated `.inc` file is produced from the dialect TableGen definitions and is required for the actual SPIR-V dialect class declaration.

## Integration Points
This header is included by code that registers, loads, or references the SPIR-V dialect. The `Decoration` forward declaration allows generated or adjacent declarations to refer to the enum without requiring the full enum header first.

## Risks
The file is intentionally minimal; the main risk is include-order fragility around generated headers and enum forward declarations. If generated dialect output changes names or required prerequisites, this wrapper must be updated. Since it exposes generated content, stale TableGen output would manifest as build failures in users of this header.

## Test/Build Signals
The key signal is successful compilation of code including `SPIRVDialect.h` without needing extra manual includes. Build failures would likely involve missing generated `SPIRVOpsDialect.h.inc`, namespace mismatches, or incomplete declaration issues for generated APIs.
