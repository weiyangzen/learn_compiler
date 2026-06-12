# Research: sources/llvm-project/mlir/examples/toy/Ch7/include/toy/CMakeLists.txt

## Purpose
Generates chapter 7 Toy dialect operation, dialect, and shape-inference interface C++ include fragments from TableGen definitions.

## Important APIs/Data Structures
Uses `mlir_tablegen` with `Ops.td` to generate `Ops.h.inc`, `Ops.cpp.inc`, `Dialect.h.inc`, and `Dialect.cpp.inc`, then creates `ToyCh7OpsIncGen`. Uses `ShapeInferenceInterface.td` to generate op-interface declarations/definitions and `ToyCh7ShapeInferenceInterfaceIncGen`.

## Control Flow
CMake sets `LLVM_TARGET_DEFINITIONS` first to `Ops.td`, emits dialect/op fragments, then switches to `ShapeInferenceInterface.td` and emits interface fragments.

## Dependencies
Depends on MLIR TableGen support, `Ops.td`, and `ShapeInferenceInterface.td`. Downstream C++ files include these generated fragments by name.

## Integration Points
Provides generated dependencies consumed by the chapter target in `Ch7/CMakeLists.txt`. `Dialect.h`, `Dialect.cpp`, and `ShapeInferencePass.cpp` rely on the generated outputs.

## Risks
Any change in TableGen output filenames or ODS definitions must be reflected in C++ includes and CMake dependency lists. Missing public targets can cause race conditions in generated-header builds.

## Test/Build Signals
Successful generation of `ToyCh7OpsIncGen` and `ToyCh7ShapeInferenceInterfaceIncGen` is the main signal. Compile failures in generated op classes reveal ODS/C++ implementation mismatches.
