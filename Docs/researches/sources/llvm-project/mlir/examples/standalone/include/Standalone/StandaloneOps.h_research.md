# Research: sources/llvm-project/mlir/examples/standalone/include/Standalone/StandaloneOps.h

## Purpose
Public C++ header for standalone dialect operation classes.

## Important APIs/Data Structures
Defines `GET_OP_CLASSES` before including generated `Standalone/StandaloneOps.h.inc`; imports builtin types, dialect, op definition, infer-type, and side-effect interfaces.

## Control Flow
Consumers include this header to get generated C++ classes for operations declared in `StandaloneOps.td`.

## Dependencies
Depends on MLIR IR/interface headers and generated tablegen output.

## Integration Points
Used by dialect initialization, pass declarations, operation implementation, and standalone tools.

## Risks
Operation API changes must be made in `.td`, not here. Generated include ordering must follow MLIR tablegen conventions.

## Test/Build Signals
Compile success of `StandaloneOps.cpp` and users of `standalone.foo` operation classes.
