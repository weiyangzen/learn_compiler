# Research: sources/llvm-project/mlir/lib/Conversion/FuncToEmitC/CMakeLists.txt

## Purpose
Defines the `MLIRFuncToEmitC` conversion library for lowering Func dialect operations to EmitC.

## Important APIs/data structures
Uses `add_mlir_conversion_library` with both `FuncToEmitC.cpp` pattern/interface implementation and `FuncToEmitCPass.cpp` pass wrapper.

## Control Flow
CMake registers the sources, exposes conversion headers, depends on generated pass declarations, and links EmitC/Func dialects with pass and transform utilities.

## Dependencies
Links EmitC dialect, Func dialect, Pass, and TransformUtils.

## Integration Points
Provides both a standalone Func-to-EmitC pass and a dialect interface consumed by the generic Convert-to-EmitC pass.

## Risks
The library must include both source files; omitting the interface file would break generic conversion, while omitting the pass file would break standalone pass registration.

## Test/build signals
Build success and tests should verify standalone and generic EmitC conversion paths for functions, calls, and returns.
