# Research: sources/llvm-project/mlir/examples/toy/Ch5/include/toy/Ops.td

## Purpose
Defines the Chapter 5 Toy dialect and operations in MLIR ODS/TableGen. These definitions generate C++ op classes, dialect declarations, traits, builders, parsers/printers hooks, and interface methods.

## Important APIs/data structures
Important definitions are `Toy_Dialect`, base `Toy_Op`, and ops `ConstantOp`, `AddOp`, `CastOp`, `FuncOp`, `GenericCallOp`, `MulOp`, `PrintOp`, `ReshapeOp`, `ReturnOp`, and `TransposeOp`. Traits include `Pure`, `FunctionOpInterface`, `CallOpInterface`, `CastOpInterface`, `ShapeInferenceOpInterface`, `SameOperandsAndResultShape`, `HasParent`, and `Terminator`.

## Control flow
ODS is evaluated at build time. Generated C++ is then completed by handwritten methods in `Dialect.cpp`, canonicalization registration in `ToyCombine.cpp`, and pass/lowering code. Runtime behavior is driven by operation traits, interfaces, assembly formats, and verifier hooks declared here.

## Dependencies
Includes MLIR function, symbol, call, cast, side-effect interfaces, and local `ShapeInferenceInterface.td`. Uses MLIR type constraints such as `F64Tensor`, `F64MemRef`, and `StaticShapeTensorOf`.

## Integration points
Feeds generated includes used by `Dialect.h` and `Dialect.cpp`. The op set is emitted by `MLIRGen.cpp`, canonicalized by `ToyCombine`, inferred by `ShapeInferencePass`, and partially lowered by `LowerToAffineLoops.cpp`.

## Risks
Changing traits or assembly formats requires synchronized updates to handwritten builders/parsers/verifiers. `PrintOp` accepts both tensor and memref to support partial lowering; this mixed legality matters for conversion.

## Test/build signals
Signals include successful `ToyCh5OpsIncGen`, compilation of generated op classes, MLIR parser/printer round trips, verifier tests, canonicalization tests, and affine lowering tests.
