# Research: sources/llvm-project/mlir/examples/toy/Ch7/include/toy/Ops.td

## Purpose
Defines the chapter 7 Toy dialect and operation set in MLIR ODS/TableGen. It extends the Toy IR with a custom struct type and struct operations while retaining tensor arithmetic, calls, returns, print, reshape, and transpose.

## Important APIs/Data Structures
Defines `Toy_Dialect`, base `Toy_Op`, `Toy_StructType`, `Toy_Type`, and ops `ConstantOp`, `AddOp`, `CastOp`, `FuncOp`, `GenericCallOp`, `MulOp`, `PrintOp`, `ReshapeOp`, `ReturnOp`, `StructAccessOp`, `StructConstantOp`, and `TransposeOp`.

## Control Flow
TableGen has build-time control only. ODS emits C++ op declarations/definitions, parser/printer hooks, builders, verifiers, folders, canonicalizer hooks, and interface declarations based on the traits and fields in this file.

## Dependencies
Depends on MLIR function, symbol, call, cast, side-effect interfaces and `toy/ShapeInferenceInterface.td`. C++ implementations in `Dialect.cpp` and `ToyCombine.cpp` must provide the declared custom methods.

## Integration Points
Generated outputs are included by `Dialect.h` and `Dialect.cpp`. Passes and MLIRGen use the generated op classes and accessors. Build generation is configured by `include/toy/CMakeLists.txt`.

## Risks
ODS and C++ must stay synchronized: custom parsers, builders, verifiers, folders, and canonicalizers declared here require matching definitions. `Toy_Type` mixes tensors and struct types, but many passes only handle tensors.

## Test/Build Signals
TableGen and C++ compilation are the first signals. Runtime signals include MLIR parsing/printing for Toy ops, verifier failures for returns/struct access/constants, and canonicalizer/folder behavior for constants and reshapes.
