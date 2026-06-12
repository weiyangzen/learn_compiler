# Research: sources/llvm-project/mlir/lib/Conversion/ComplexToStandard/CMakeLists.txt

## Purpose
Defines the `MLIRComplexToStandard` library for expanding Complex dialect operations into Arith, Math, and residual primitive Complex operations.

## Important APIs/data structures
Uses `add_mlir_conversion_library` with `ComplexToStandard.cpp`, generated pass dependency, and public conversion headers.

## Control Flow
CMake registers the implementation and links arithmetic/math dialect support plus the shared division conversion library.

## Dependencies
Links Arith dialect, shared Complex division conversion, Complex dialect, IR, Math dialect, and Transforms.

## Integration Points
Used in pipelines that want complex math decomposed before lowerings to LLVM, libm, or other targets.

## Risks
The shared division library is required for `complex.div` lowering. Consumers may still need later passes to remove legal residual `complex.create`, `complex.re`, and `complex.im`.

## Test/build signals
Build success and tests should cover broad complex math expansion, pass option handling for division range mode, and downstream compatibility with later lowerings.
