# Research: sources/llvm-project/mlir/examples/toy/Ch6/include/toy/CMakeLists.txt

## Purpose
Generates Chapter 6 Toy dialect/op and shape inference interface include files from TableGen.

## Important APIs/data structures
Uses `mlir_tablegen` to generate `Ops.h.inc`, `Ops.cpp.inc`, `Dialect.h.inc`, `Dialect.cpp.inc`, `ShapeInferenceOpInterfaces.h.inc`, and `ShapeInferenceOpInterfaces.cpp.inc`. Public targets are `ToyCh6OpsIncGen` and `ToyCh6ShapeInferenceInterfaceIncGen`.

## Control flow
The script first sets `LLVM_TARGET_DEFINITIONS` to `Ops.td` and emits op/dialect generated files, then switches to `ShapeInferenceInterface.td` and emits interface generated files.

## Dependencies
Depends on MLIR TableGen macros and local `.td` definitions.

## Integration points
The generated targets are dependencies of `toyc-ch6` and feed `Dialect.h`, `Dialect.cpp`, and shape inference implementation.

## Risks
Generated file names must match hard-coded includes. Chapter-specific target names must stay distinct from Ch5 to avoid build graph collisions.

## Test/build signals
Successful build of the generated targets and compilation of Ch6 Toy MLIR sources are the main signals.
