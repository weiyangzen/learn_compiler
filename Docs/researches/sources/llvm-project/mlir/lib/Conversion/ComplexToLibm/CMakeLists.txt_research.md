# Research: sources/llvm-project/mlir/lib/Conversion/ComplexToLibm/CMakeLists.txt

## Purpose
Defines the `MLIRComplexToLibm` library that lowers selected Complex dialect operations to libm function calls.

## Important APIs/data structures
Uses `add_mlir_conversion_library` with `ComplexToLibm.cpp` and generated pass base dependency.

## Control Flow
The target registers the source, public include directory, generated pass dependency, LLVM `Core` component, and public MLIR libraries used for call declaration and dialect conversion.

## Dependencies
Links Complex dialect, DialectUtils, Func dialect, Pass, and TransformUtils.

## Integration Points
This target provides the Complex-to-libm pass used when lowering complex math through C library calls instead of expanding into scalar math operations.

## Risks
The library requires Func dialect because conversions emit private `func.func` declarations and `func.call` operations.

## Test/build signals
Build target success and pass tests should verify libm symbol declaration and call replacement for float and double complex operations.
