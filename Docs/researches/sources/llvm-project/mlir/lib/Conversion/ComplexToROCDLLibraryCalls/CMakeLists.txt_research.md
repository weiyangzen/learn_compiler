# Research: sources/llvm-project/mlir/lib/Conversion/ComplexToROCDLLibraryCalls/CMakeLists.txt

## Purpose
Defines the `MLIRComplexToROCDLLibraryCalls` conversion library for rewriting complex math to ROCm device-library calls.

## Important APIs/data structures
Uses `add_mlir_conversion_library` with `ComplexToROCDLLibraryCalls.cpp`, public conversion headers, and generated pass definitions.

## Control Flow
CMake registers the implementation, generated pass dependency, LLVM `Core` component, and libraries required for Complex/Func pattern rewriting.

## Dependencies
Links Complex dialect, Func dialect, Pass, and TransformUtils.

## Integration Points
The target supports ROCm/ROCDL-oriented lowering pipelines that prefer OCML complex functions.

## Risks
Missing Func linkage breaks emitted call operations. This CMake target does not link ROCDL itself; it emits function calls by name for later target/runtime resolution.

## Test/build signals
Build success and conversion tests should verify OCML symbol names for f32/f64 complex ops and the pass target legality.
