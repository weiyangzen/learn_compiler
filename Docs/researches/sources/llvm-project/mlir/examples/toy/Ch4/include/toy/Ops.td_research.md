# Research: sources/llvm-project/mlir/examples/toy/Ch4/include/toy/Ops.td

## Purpose
Defines the Ch4 Toy dialect operations with additional interfaces for shape inference, call resolution, and cast behavior. This ODS file is the declarative contract for Ch4's optimization and inference passes.

## Important APIs/Data Structures
- Includes MLIR call, cast, function, symbol, and side-effect interfaces plus `toy/ShapeInferenceInterface.td`.
- Adds `CastOp` with `CastOpInterface`, `ShapeInferenceOpInterface`, `Pure`, and `SameOperandsAndResultShape` traits.
- Adds `ShapeInferenceOpInterface` declarations to `AddOp`, `MulOp`, and `TransposeOp`.
- Adds `CallOpInterface` to `GenericCallOp` and optional arg/result attributes.
- Retains existing Toy operations, custom formats, builders, canonicalizers, and verifiers.

## Control Flow
At build time, TableGen emits operation classes and interface hooks. At runtime, Ch4 passes can detect operations implementing `ShapeInferenceOpInterface` and call `inferShapes()`, while generic call/cast infrastructure can use MLIR's standard interfaces.

## Dependencies
Depends on generated shape inference interface definitions from `ShapeInferenceInterface.td` and MLIR call/cast/function/side-effect TableGen definitions. Handwritten C++ must implement declared interface methods.

## Integration Points
`Dialect.h` exposes the generated operation classes, `Dialect.cpp` implements operation behavior, `ShapeInferencePass.cpp` uses the interface, and `MLIRGen.cpp` can produce Ch4 operations such as casts where needed.

## Risks
Every `DeclareOpInterfaceMethods` entry creates a C++ implementation obligation. Type and shape inference behavior must be consistent with verifiers and canonicalization patterns, or passes may produce invalid ranked tensor types. Adding optional call attributes changes assembly/API expectations for `GenericCallOp`.

## Test/Build Signals
Build signals are `ToyCh4OpsIncGen` and `ToyCh4ShapeInferenceInterfaceIncGen` succeeding. Runtime signals are Ch4 pass pipelines inferring shapes, parsing/printing `toy.cast`, and verifier-clean `toy.generic_call`/transpose/arithmetic IR.
