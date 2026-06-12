# Research: sources/llvm-project/mlir/examples/standalone/include/Standalone/StandaloneTypes.h

## Purpose
Public C++ header for standalone dialect generated type classes.

## Important APIs/Data Structures
Defines `GET_TYPEDEF_CLASSES` before including generated `Standalone/StandaloneOpsTypes.h.inc`.

## Control Flow
Consumers include this header to access generated type classes such as `CustomType`.

## Dependencies
Depends on MLIR builtin types and tablegen output from `StandaloneTypes.td`.

## Integration Points
Used by dialect registration, C API implementation, and any C++ code constructing/querying standalone types.

## Risks
Type API is generated from `.td`; manual edits here should remain limited to includes and generated include control macros.

## Test/Build Signals
Compile success and C/Python tests constructing `!standalone.custom<...>`.
