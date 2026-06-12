# Research: sources/llvm-project/mlir/examples/transform/Ch3/include/MyExtension.td

## Purpose
This ODS file extends the Chapter 2 operation model with typed handles and a second transformation that replaces call-like operations.

## Important APIs/Data Structures
It defines `ChangeCallTargetOp` with `TransformEachOpTrait`, accepting either `Transform_ConcreteOpType<"func.call">` or `CallOpInterfaceHandle`, and declares an `applyToOne` method for `func::CallOp`. It also defines `CallToOp`, which consumes a `CallOpInterfaceHandle`, returns a `TransformHandleTypeInterface`, uses `FunctionalStyleTransformOpTrait`, and declares `applyToOne` for `CallOpInterface`.

## Control Flow
TableGen generates op classes whose TransformEach trait dispatches to per-payload `applyToOne` methods implemented in `Ch3/lib/MyExtension.cpp`.

## Dependencies
Dependencies are the local `MyExtensionTypes.td`, Transform dialect/type/interface ODS files, `OpBase.td`, and side-effect interfaces.

## Integration Points
It integrates with the custom `CallOpInterfaceHandle` type to enforce payload constraints earlier than the Chapter 2 generic handle. The two operations integrate with the transform interpreter through generated `TransformOpInterface` implementations.

## Risks
Risks include type/interface mismatch: `ChangeCallTargetOp` still only accepts concrete `func.call` for mutation even though handles may represent call-like interfaces. `CallToOp` creates a new payload op via C++ logic, so the ODS result contract must match the result mapping performed in implementation.

## Test/Build Signals
Build signals are successful op generation and successful compilation of matching `applyToOne` C++ signatures. Runtime signals are payload type checking through both ODS constraints and the custom handle type verifier.
