# Research: sources/llvm-project/mlir/examples/standalone/include/Standalone/StandaloneOps.td

## Purpose
Defines the example `standalone.foo` operation.

## Important APIs/Data Structures
`Standalone_FooOp` extends `Standalone_Op<"foo">` with `Pure` and `SameOperandsAndResultType`, one `i32` input, one `i32` result, and a custom assembly format.

## Control Flow
Tablegen turns this op definition into C++ declarations/definitions and Python op bindings when included by the Python wrapper `.td`.

## Dependencies
Depends on `StandaloneTypes.td`, `InferTypeOpInterface.td`, and `SideEffectInterfaces.td`.

## Integration Points
Registered by `StandaloneDialect::initialize`, parsed by `standalone-opt`, and exercised by Python smoketests.

## Risks
The op is intentionally narrow: it only accepts `i32`. Trait and assembly format changes affect C++, parser/printer, docs, and Python bindings.

## Test/Build Signals
Generated op files, successful parsing of `%1 = standalone.foo %0 : i32`, and documentation generation.
