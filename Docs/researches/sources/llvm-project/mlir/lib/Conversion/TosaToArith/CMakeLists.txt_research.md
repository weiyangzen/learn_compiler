# Research: sources/llvm-project/mlir/lib/Conversion/TosaToArith/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRTosaToArith` conversion library.

## Important APIs/data structures
The library contains `TosaToArith.cpp` and `TosaToArithPass.cpp`, adds TOSA and IR header directories, and depends on generated conversion pass declarations.

## Control Flow
CMake registers the conversion target and links the dialect and transform libraries needed by the TOSA-to-Arith source files. There is no runtime logic in this file.

## Dependencies
Linked dependencies include MLIRArithDialect, MLIRIR, MLIRPass, MLIRTosaDialect, MLIRTosaTransforms, and MLIRSupport.

## Integration Points
The target is the build unit for TOSA-to-Arith pattern population and pass implementation used by conversion pipelines.

## Risks
This file only describes build wiring; behavior depends on the corresponding `.cpp` files, which are outside this work item. Missing TOSA transforms or generated pass declarations would break the target.

## Test/build signals
Build success validates source availability, generated pass dependencies, and link coverage. Functional tests should run the TOSA-to-Arith pass from the built library.
