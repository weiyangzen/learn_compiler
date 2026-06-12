# Research: sources/llvm-project/mlir/lib/Conversion/MathToFuncs/CMakeLists.txt

## Purpose
This CMake file builds the `MLIRMathToFuncs` conversion library, which outlines software implementations for selected Math operations into local `func.func` definitions.

## Important APIs/data structures
The target uses `add_mlir_conversion_library` with `MathToFuncs.cpp` as its implementation source. It exports the conversion include directory and depends on `MLIRConversionPassIncGen`.

## Control flow
CMake declares the library, attaches generated pass dependencies, links LLVM `Core`, and exposes the dialects and utilities needed by the source implementation.

## Dependencies
The public dependencies are Arith, ControlFlow, Func, LLVM dialect, Math, Pass, SCF, Transforms, Vector dialect, and Vector utils. These reflect the outlined implementations' use of arithmetic, branches, functions, linkage attributes, loops, and vector scalarization.

## Integration points
Tools or libraries needing the Math-to-Funcs pass or pattern logic link this target. Public linkage allows downstream conversion pipelines to see all dialects introduced by the generated helper functions.

## Risks
The implementation relies on several dialects that are introduced as intermediate IR, so removing any dependency can create link or runtime dialect-loading failures. The closing parenthesis indentation is unusual but syntactically part of the target declaration.

## Test/build signals
Build success should confirm generated pass headers and all dialect symbols are available. Conversion tests should link this library into an MLIR optimizer-style binary and exercise IPowI, FPowI, ctlz, and vector scalarization paths.
