# Research: sources/llvm-project/mlir/lib/Conversion/ComplexToSPIRV/ComplexToSPIRV.cpp

## Purpose
Implements patterns that lower basic Complex dialect construction, constants, and component extraction to SPIR-V composite operations.

## Important APIs/data structures
Defines `ConstantOpPattern`, `CreateOpPattern`, `ReOpPattern`, and `ImOpPattern`, all using `SPIRVTypeConverter` through `OpConversionPattern`. The exported API is `populateComplexToSPIRVPatterns`.

## Control Flow
`complex.constant` converts the result type to a SPIR-V shaped type and emits `spirv.ConstantOp` with dense element values. `complex.create` emits `spirv.CompositeConstructOp`. `complex.re` and `complex.im` emit `spirv.CompositeExtractOp` from indices 0 and 1. Pattern population installs all four patterns.

## Dependencies
Depends on Complex dialect, SPIR-V ops, SPIR-V type conversion, and dialect conversion.

## Integration Points
Called by `ComplexToSPIRVPass.cpp` after the pass builds a target environment and type converter. These patterns handle only representation-level complex operations, not full complex arithmetic.

## Risks
Constant lowering assumes the converted type is a `ShapedType`, which may reject unsupported SPIR-V complex representations. Arithmetic Complex ops require other lowerings before this pass can fully eliminate the dialect.

## Test/build signals
Tests should verify type conversion failures are reported, constants become SPIR-V constants, construction uses composite construct, and re/im extraction indexes are stable.
