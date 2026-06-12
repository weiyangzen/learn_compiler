# Research: sources/llvm-project/mlir/examples/toy/Ch6/include/toy/Ops.td

## Purpose
Defines the Chapter 6 Toy dialect and operations in ODS/TableGen. The op set matches the listed Chapter 5 op definitions.

## Important APIs/data structures
Defines `Toy_Dialect`, `Toy_Op`, and operations `ConstantOp`, `AddOp`, `CastOp`, `FuncOp`, `GenericCallOp`, `MulOp`, `PrintOp`, `ReshapeOp`, `ReturnOp`, and `TransposeOp`, with traits/interfaces for purity, calls, functions, casts, side effects, shape inference, and terminators.

## Control flow
At build time, TableGen emits dialect and op C++ declarations/definitions. At runtime, handwritten code in `Dialect.cpp`, canonicalization, shape inference, and lowering passes provide behavior.

## Dependencies
Includes MLIR function, symbol, call, cast, side-effect interfaces, and local `ShapeInferenceInterface.td`.

## Integration points
Generated headers/classes are used throughout Ch6 Toy compiler sources, including later LLVM lowering outside this listed subset.

## Risks
ODS changes require synchronized changes in handwritten C++ methods and conversion patterns. `PrintOp` supports both tensor and memref operands to straddle partial lowering.

## Test/build signals
Signals include successful `ToyCh6OpsIncGen`, compilation of Ch6 sources, verifier/parser round trips, and downstream lowering tests.
