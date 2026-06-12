# Research: sources/llvm-project/mlir/lib/Conversion/ComplexToSPIRV/ComplexToSPIRVPass.cpp

## Purpose
Defines the pass wrapper that applies Complex-to-SPIR-V conversion patterns under a SPIR-V target environment.

## Important APIs/data structures
`ConvertComplexToSPIRVPass` derives from the generated pass base. It uses `spirv::lookupTargetEnvOrDefault`, `SPIRVConversionTarget`, `SPIRVConversionOptions`, and `SPIRVTypeConverter`.

## Control Flow
The pass obtains the root operation and target environment, constructs a SPIR-V conversion target and type converter, marks `UnrealizedConversionCastOp` legal as a bridge for unrelated dialects, populates Complex-to-SPIR-V patterns, and applies partial conversion. Failure signals pass failure.

## Dependencies
Depends on the pattern population header, SPIR-V dialect, SPIR-V conversion support, generated pass declarations, and dialect conversion.

## Integration Points
This pass is the public driver for `ComplexToSPIRV.cpp` patterns and is registered through generated pass infrastructure.

## Risks
The pass only installs Complex-specific patterns, so pipelines must pre-lower unsupported Complex arithmetic. Target environment limitations can reject types that appear legal in generic MLIR.

## Test/build signals
Tests should run the pass with default and explicit SPIR-V target attributes, verify legal unrealized casts, and check that conversion failure occurs when unsupported Complex ops remain illegal.
