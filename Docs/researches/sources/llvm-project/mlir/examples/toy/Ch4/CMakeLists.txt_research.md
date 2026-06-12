# Research: sources/llvm-project/mlir/examples/toy/Ch4/CMakeLists.txt

## Purpose
Defines the build for the Ch4 Toy compiler target, adding shape inference interface generation and the shape inference pass to the Ch3 optimization-enabled compiler.

## Important APIs/Data Structures
- Descends into `include` for operation and shape-interface TableGen output.
- Generates `ToyCombine.inc` from `mlir/ToyCombine.td`.
- Builds `toyc-ch4` from driver, AST dumper, MLIR generator, dialect, `ShapeInferencePass.cpp`, and `ToyCombine.cpp`.
- Adds dependencies on `ToyCh4OpsIncGen`, `ToyCh4ShapeInferenceInterfaceIncGen`, and `ToyCh4CombineIncGen`.
- Links MLIR analysis, cast/call/function interfaces, IR, parser, pass, side-effect interfaces, and transforms.

## Control Flow
CMake generates ODS and interface headers first, then compiles all Ch4 sources with generated include directories and links the MLIR libraries required by new interfaces and passes.

## Dependencies
Depends on the Ch4 `include/toy/CMakeLists.txt` TableGen targets, MLIR interface libraries, pass infrastructure, and generated rewrite patterns.

## Integration Points
This is the build hub for the Ch4 executable. It wires the public `createShapeInferencePass()` declaration to its implementation and ensures generated interface declarations are available to `Dialect.h` and operation definitions.

## Risks
Shape-interface declarations and definitions must be generated in sync; stale generated files can cause missing method or vtable-like link errors. The added cast/call interface includes require matching link libraries. Generated include path ordering matters for `toy/ShapeInferenceOpInterfaces.h.inc`.

## Test/Build Signals
Primary signal is building `toyc-ch4`. Runtime signals include `toyc-ch4 -emit=mlir` and optimized/pass-enabled runs that perform canonicalization and shape inference without verifier failures.
