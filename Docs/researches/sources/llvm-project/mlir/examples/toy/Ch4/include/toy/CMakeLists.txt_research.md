# Research: sources/llvm-project/mlir/examples/toy/Ch4/include/toy/CMakeLists.txt

## Purpose
Defines Ch4 TableGen generation for Toy dialect operations and the custom shape inference operation interface.

## Important APIs/Data Structures
- Uses `Ops.td` to generate `Ops.h.inc`, `Ops.cpp.inc`, `Dialect.h.inc`, and `Dialect.cpp.inc`, then declares `ToyCh4OpsIncGen`.
- Uses `ShapeInferenceInterface.td` to generate `ShapeInferenceOpInterfaces.h.inc` and `ShapeInferenceOpInterfaces.cpp.inc`.
- Declares `ToyCh4ShapeInferenceInterfaceIncGen` for interface-generated files.

## Control Flow
CMake runs one TableGen phase for operations/dialect definitions and a second phase for op-interface declarations/definitions, making both available as public generated targets.

## Dependencies
Depends on MLIR TableGen, Ch4 `Ops.td`, and `ShapeInferenceInterface.td`. Generated interface declarations are included by `ShapeInferenceInterface.h` and ultimately by `Dialect.h`.

## Integration Points
The parent Ch4 target depends on both generated targets so operation classes and shape inference interface declarations are ready before compiling dialect, MLIR generation, and pass sources.

## Risks
Interface method signatures in TableGen must match C++ implementations for operations declaring the interface. Omitting the interface target causes missing `toy/ShapeInferenceOpInterfaces.h.inc` errors.

## Test/Build Signals
Build signals are successful generation of both operation and interface `.inc` files and successful compilation of Ch4 dialect/pass sources that include them.
