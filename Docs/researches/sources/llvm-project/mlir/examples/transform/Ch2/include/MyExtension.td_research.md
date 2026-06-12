# Research: sources/llvm-project/mlir/examples/transform/Ch2/include/MyExtension.td

## Purpose
This ODS file defines the Chapter 2 custom Transform dialect operation `transform.my.change_call_target`.

## Important APIs/Data Structures
The key operation is `ChangeCallTargetOp`, an `Op<Transform_Dialect, "my.change_call_target">` that declares `TransformOpInterface` and `MemoryEffectsOpInterface` methods. Its operands are a `TransformHandleTypeInterface` handle named `call` and a `StrAttr` named `new_target`; it has no results and a custom assembly format `$call , $new_target attr-dict : type($call)`.

## Control Flow
TableGen reads this file to produce C++ op declarations and definitions. At runtime, the generated op class calls the C++ `apply` and `getEffects` implementations supplied in `Ch2/lib/MyExtension.cpp`.

## Dependencies
Dependencies are Transform dialect ODS definitions, Transform interfaces, `OpBase.td`, and side-effect interfaces.

## Integration Points
It integrates with the Transform interpreter through the declared interfaces and with documentation generation through `add_mlir_doc` in the include CMake file.

## Risks
The ODS type constraint accepts any transform handle type, so the C++ implementation must dynamically reject non-`func.call` payloads. The string callee avoids symbol verification in transform IR, which makes unresolved targets possible until later payload verification.

## Test/Build Signals
Test/build signals are successful TableGen generation and parser support for the specified assembly syntax. Runtime signals include silenceable failures for handles mapped to non-call payload operations.
