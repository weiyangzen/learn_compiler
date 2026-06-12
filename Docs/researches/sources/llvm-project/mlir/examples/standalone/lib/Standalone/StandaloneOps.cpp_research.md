# Research: sources/llvm-project/mlir/examples/standalone/lib/Standalone/StandaloneOps.cpp

## Purpose
Materializes generated C++ definitions for standalone operations.

## Important APIs/Data Structures
Defines `GET_OP_CLASSES` before including generated `Standalone/StandaloneOps.cpp.inc`.

## Control Flow
The file includes the operation and dialect headers, then lets generated tablegen code provide operation class method definitions.

## Dependencies
Depends on `StandaloneOps.h`, `StandaloneDialect.h`, and generated op definition include output.

## Integration Points
Compiled into `MLIRStandalone` so tools and bindings can use operation classes and parser/printer hooks.

## Risks
Behavior is entirely generated from `.td`; implementation changes belong in ODS definitions or custom generated hooks.

## Test/Build Signals
Successful compilation and use of `standalone.foo` op in tools/tests.
