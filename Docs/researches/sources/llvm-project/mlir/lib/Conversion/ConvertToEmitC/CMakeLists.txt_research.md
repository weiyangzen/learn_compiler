# Research: sources/llvm-project/mlir/lib/Conversion/ConvertToEmitC/CMakeLists.txt

## Purpose
Defines the generic `MLIRConvertToEmitC` conversion library, which delegates EmitC lowering through dialect interfaces.

## Important APIs/data structures
Uses `add_mlir_conversion_library` with `ConvertToEmitCPass.cpp`. It depends on both generated pass declarations and generated Convert-to-EmitC pattern interface code.

## Control Flow
CMake compiles the generic pass and links concrete dialect-to-EmitC libraries so their interfaces/patterns can be available in conversion pipelines.

## Dependencies
Links ArithToEmitC, FuncToEmitC, MemRefToEmitC, Pass, SCFToEmitC, and TransformUtils.

## Integration Points
This target is the umbrella pass for converting multiple loaded dialects to EmitC through `ConvertToEmitCPatternInterface`.

## Risks
If concrete conversion libraries are not linked, the generic pass may find fewer dialect interfaces and leave operations unconverted.

## Test/build signals
Build success and tests should verify interface-generated code exists, filter-dialect mode works, and aggregate conversion can lower supported Arith/Func/MemRef/SCF operations.
