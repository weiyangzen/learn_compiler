# Research: sources/llvm-project/mlir/lib/Conversion/TosaToLinalg/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRTosaToLinalg` conversion library. The target packages the implementation patterns, named-op patterns, and pass entry points for converting TOSA operations to Linalg, Tensor, SCF, Arith, Math, and related dialect constructs.

## Important APIs/data structures
The central build API is `add_mlir_conversion_library`. The source list includes `TosaToLinalg.cpp`, `TosaToLinalgNamed.cpp`, `TosaToLinalgNamedPass.cpp`, and `TosaToLinalgPass.cpp`. It also declares `MLIRConversionPassIncGen` as a dependency for generated pass definitions.

## Control Flow
At configure/generation time, CMake creates one conversion library target with public link dependencies. There is no runtime control flow, but the source ordering documents the grouping: generic conversions, named Linalg conversions, and pass wrappers.

## Dependencies
Public link dependencies include Arith, DialectUtils, IR, Index, Linalg, LinalgUtils, Math, Pass, Support, Tensor, TOSA, TOSA transforms, and Transforms libraries. Header include directories point at TOSA dialect and MLIR IR headers.

## Integration Points
Downstream tools and aggregate MLIR conversion libraries link this target to expose the TOSA-to-Linalg passes and pattern population APIs.

## Risks
Missing a dialect or utility dependency can cause link failures, especially because the implementation uses named Linalg ops, tensor shape utilities, index ops, math ops, and TOSA transform helpers. Adding a new converter may require updating this file.

## Test/build signals
Successful build of `MLIRTosaToLinalg` is the main signal. Link failures around `linalg`, `index`, `math`, or TOSA transform symbols point to stale dependency declarations.
