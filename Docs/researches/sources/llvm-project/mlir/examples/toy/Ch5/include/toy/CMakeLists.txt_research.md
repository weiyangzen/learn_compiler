# Research: sources/llvm-project/mlir/examples/toy/Ch5/include/toy/CMakeLists.txt

## Purpose
Generates Chapter 5 Toy dialect, operation, and shape inference interface C++ include files from TableGen definitions.

## Important APIs/data structures
Uses `set(LLVM_TARGET_DEFINITIONS Ops.td)`, `mlir_tablegen` for `Ops.h.inc`, `Ops.cpp.inc`, `Dialect.h.inc`, and `Dialect.cpp.inc`, plus `add_public_tablegen_target(ToyCh5OpsIncGen)`. It then switches to `ShapeInferenceInterface.td` and generates `ShapeInferenceOpInterfaces.h.inc` and `.cpp.inc`.

## Control flow
CMake first points TableGen at `Ops.td` and emits operation/dialect declarations and definitions. It then points TableGen at the interface `.td` and emits op-interface declarations/definitions.

## Dependencies
Depends on MLIR's TableGen macros and the local `Ops.td` and `ShapeInferenceInterface.td` files. Downstream C++ source files include the generated files.

## Integration points
The public targets are listed as dependencies of `toyc-ch5` in the chapter CMake file, preventing source compilation before generated headers exist.

## Risks
Target names are chapter-specific; copy/paste errors would break chapter isolation. Generated file names must match includes in `Dialect.h`, `Dialect.cpp`, and `ShapeInferencePass.cpp`.

## Test/build signals
Successful generation of all six `.inc` files and successful compilation of dialect and shape inference sources are the primary signals.
