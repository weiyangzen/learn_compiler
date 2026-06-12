# Research: sources/llvm-project/mlir/examples/transform/Ch3/lib/MyExtension.cpp

## Purpose
This file implements and registers the Chapter 3 Transform dialect extension, including generated transform operations and a custom handle type for call-like payload operations.

## Important APIs/Data Structures
Important structures are `MyExtension`, generated typedef/op classes, `ChangeCallTargetOp`, `CallToOp`, and `CallOpInterfaceHandleType`. `MyExtension::init` declares generated `scf` and `func` dialects, registers generated types, references generated type parser/printer helpers, and registers generated transform ops. `ChangeCallTargetOp::applyToOne` updates a `func::CallOp`; `CallToOp::applyToOne` replaces any `CallOpInterface` payload with a new unregistered `my.mm4` operation and maps it to the result handle. `CallOpInterfaceHandleType::checkPayload` verifies all mapped payload ops implement `CallOpInterface`.

## Control Flow
`registerMyExtension` adds the extension to a registry. Once loaded, the Transform interpreter can parse the custom handle type and ops. TransformEach dispatch calls `applyToOne` per payload op, while the custom type checker validates handle associations before transformations proceed.

## Dependencies
Dependencies include the chapter header, Func ops, SCF dialect, Transform dialect/types, dialect implementation support, `CallInterfaces`, and LLVM `TypeSwitch` support.

## Integration Points
Integration points are the generated TableGen classes, the chapter `transform-opt` executable, Transform dialect type injection through `registerTypes`, and interpreter result mapping through `ApplyToEachResultList`.

## Risks
Risks include the deliberate creation of an unregistered `my.mm4` operation, which is acceptable for the tutorial but fragile in stricter pipelines. `ChangeCallTargetOp` is narrower than the custom handle type because it rewrites only `func.call`. Replacing calls must preserve result and operand conventions expected by users of the payload IR.

## Test/Build Signals
Build signals are successful generation of both op and typedef `.inc` files, compilation of `applyToOne` signatures matching ODS declarations, and successful linking into `MyExtensionCh3`. Runtime signals include handle-type verifier failures for non-call-interface payloads and result-handle mapping for replacements.
