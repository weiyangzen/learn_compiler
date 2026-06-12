# Research: sources/llvm-project/mlir/lib/Conversion/ArithAndMathToAPFloat/CMakeLists.txt

## Purpose

This CMake file defines three APFloat-related MLIR libraries: shared utilities, arith-to-APFloat conversion, and math-to-APFloat conversion.

## Important APIs/data structures

- `add_mlir_library(MLIRArithAndMathToAPFloatUtils ...)` builds `Utils.cpp` as a shared helper library.
- `add_mlir_conversion_library(MLIRArithToAPFloat ...)` builds `ArithToAPFloat.cpp`.
- `add_mlir_conversion_library(MLIRMathToAPFloat ...)` builds `MathToAPFloat.cpp`.
- `PARTIAL_SOURCES_INTENDED` marks these as intentionally partial library groupings.
- Both conversion libraries depend on `MLIRConversionPassIncGen` for generated pass definitions.

## Control Flow

CMake first creates the shared utility target, then creates the arith and math conversion targets that link against it. Each conversion target also declares its dialect, function utility, vector, and transform dependencies.

## Dependencies

The utility target links `MLIRArithDialect` and `MLIRVectorDialect`. `MLIRArithToAPFloat` links APFloat utilities, Arith dialect/transforms, Func dialect/utilities, Vector dialect, and LLVM Core. `MLIRMathToAPFloat` links Transform utils, APFloat utilities, Math dialect, Func dialect/utilities, Vector dialect, and LLVM Core.

## Integration Points

These targets provide the generated conversion passes and support routines used by MLIR tools or pipelines that need APFloat runtime-call lowering. Public link dependencies make the utility and dialect APIs available to downstream users.

## Risks

The `ADDITIONAL_HEADER_DIRS` entries reference `ArithToLLVM` and `MathToLLVM` include directories, which may be intentional reuse or historical naming; if headers move, include path assumptions should be checked. Missing `MLIRArithAndMathToAPFloatUtils` in either conversion target would break shared helper references.

## Test/build signals

Successful builds of `MLIRArithAndMathToAPFloatUtils`, `MLIRArithToAPFloat`, and `MLIRMathToAPFloat` are the primary signals. Running the arith and math APFloat conversion pass tests validates generated pass dependencies and linkage to shared utility functions.
