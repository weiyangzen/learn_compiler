# Research: sources/llvm-project/mlir/examples/toy/Ch2/include/toy/Dialect.h

## Purpose
Declares the generated Toy MLIR dialect and operation C++ classes for Ch2. It is the central include used by dialect implementation, MLIR generation, optimization code, and the compiler driver when referencing Toy ops.

## Important APIs/Data Structures
- Includes MLIR dialect, symbol-table, bytecode, function, call, and side-effect interface headers needed by generated op classes.
- Includes generated `toy/Dialect.h.inc` for the `ToyDialect` declaration.
- Defines `GET_OP_CLASSES` before including `toy/Ops.h.inc`, exposing generated operation classes such as `FuncOp`, `ConstantOp`, `AddOp`, `MulOp`, `GenericCallOp`, `PrintOp`, `ReshapeOp`, `ReturnOp`, and `TransposeOp`.

## Control Flow
This header has no runtime control flow. Its generated declarations are instantiated by TableGen and implemented by `mlir/Dialect.cpp` plus generated `Ops.cpp.inc` definitions.

## Dependencies
Depends on generated include files produced from `Ops.td` and on MLIR interface headers that match the traits/interfaces declared in ODS.

## Integration Points
Included by `mlir/Dialect.cpp`, `mlir/MLIRGen.cpp`, chapter `toyc.cpp`, and, in Ch3+, canonicalization code. It ties source-level Toy constructs to MLIR operation classes used throughout the chapter.

## Risks
Generated headers must exist before consumers compile, so the CMake `ToyCh2OpsIncGen` dependency is required. If ODS traits/interfaces change without matching C++ includes or implementations, compile or link failures will occur.

## Test/Build Signals
Build signal is successful TableGen generation of `Dialect.h.inc`, `Dialect.cpp.inc`, `Ops.h.inc`, and `Ops.cpp.inc`, followed by compilation of dialect and codegen sources. Runtime signal is the driver loading `mlir::toy::ToyDialect` and parsing/printing Toy dialect IR.
