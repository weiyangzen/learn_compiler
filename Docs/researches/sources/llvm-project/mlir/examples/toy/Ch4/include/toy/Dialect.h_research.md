# Research: sources/llvm-project/mlir/examples/toy/Ch4/include/toy/Dialect.h

## Purpose
Declares the Ch4 Toy MLIR dialect and operation classes, now including interfaces needed for shape inference, calls, and casts. It is the public C++ surface for Toy operations used by generation, verification, canonicalization, and the shape inference pass.

## Important APIs/Data Structures
- Includes MLIR dialect, symbol-table, bytecode, builtin type, call, cast, function, and side-effect interface headers.
- Includes `toy/ShapeInferenceInterface.h` so generated operations can declare `ShapeInferenceOpInterface` methods.
- Includes generated `toy/Dialect.h.inc` for `ToyDialect` and generated `toy/Ops.h.inc` for operation classes.
- Exposes Ch4 additions such as `CastOp` and operations implementing shape inference interfaces.

## Control Flow
This header only declares generated types. Runtime behavior comes from `mlir/Dialect.cpp`, generated interface definitions, and passes that query these op interfaces.

## Dependencies
Depends on generated ODS headers from `Ops.td` and generated shape-interface headers from `ShapeInferenceInterface.td`. It must stay synchronized with CMake TableGen targets and MLIR interface libraries.

## Integration Points
Included by Ch4 MLIR generation, dialect implementation, shape inference pass implementation, and canonicalization code. It lets passes query interfaces without depending directly on operation internals.

## Risks
Missing interface generation or missing `MLIRCastInterfaces`/`MLIRCallInterfaces` link dependencies will break builds. Interface declarations in ODS require matching C++ method definitions for operations that declare them.

## Test/Build Signals
Build signals include successful `ToyCh4OpsIncGen` and `ToyCh4ShapeInferenceInterfaceIncGen` generation and successful linking with cast/call interface libraries. Runtime signal is Ch4 accepting Toy IR that uses `toy.cast`, callable `toy.generic_call`, and shape-inference-aware operations.
