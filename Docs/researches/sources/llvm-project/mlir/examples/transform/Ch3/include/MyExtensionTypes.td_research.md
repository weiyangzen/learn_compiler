# Research: sources/llvm-project/mlir/examples/transform/Ch3/include/MyExtensionTypes.td

## Purpose
This ODS file defines the Chapter 3 custom Transform dialect handle type used for payload operations implementing `CallOpInterface`.

## Important APIs/Data Structures
The key type is `CallOpInterfaceHandle`, a `TypeDef<Transform_Dialect, "CallOpInterfaceHandle">` with `TransformHandleTypeInterface` methods. Its mnemonic is `my.call_op_interface` and it has an empty assembly format.

## Control Flow
TableGen emits typedef declarations and definitions. The generated class requires C++ implementation of the `TransformHandleTypeInterface` payload checker in `Ch3/lib/MyExtension.cpp`.

## Dependencies
Dependencies are `AttrTypeBase.td`, Transform dialect ODS, and Transform interface ODS.

## Integration Points
It integrates with `Ch3/include/MyExtension.td`, where operations use `CallOpInterfaceHandle` as an operand constraint, and with the Transform dialect extension registration, which injects this type into the Transform dialect.

## Risks
The type is only meaningful if its C++ `checkPayload` implementation remains aligned with the declared summary. If the payload checker is too permissive or too strict, transform scripts can fail later or reject valid call-like operations.

## Test/Build Signals
Build signals are generated `MyExtensionTypes.h.inc` and `MyExtensionTypes.cpp.inc`, plus successful registration through `registerTypes` in the extension implementation.
