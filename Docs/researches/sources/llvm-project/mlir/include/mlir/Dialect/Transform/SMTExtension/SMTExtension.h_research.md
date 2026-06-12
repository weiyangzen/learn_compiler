# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/SMTExtension/SMTExtension.h

## Purpose
Declares registration for the SMT extension of the Transform dialect.

## Important APIs/data structures
Exposes `mlir::transform::registerSMTExtension(DialectRegistry &dialectRegistry)`. The header also includes bytecode, Transform dialect/interfaces, and op implementation support.

## Control flow
No local implementation. Clients call the registration hook to make SMT extension ops and dependencies available.

## Dependencies
Depends on Transform dialect headers and MLIR op support, unlike other small extension registration headers that only forward declare the registry.

## Integration points
Used by tools that parse or interpret `transform.smt.*` operations.

## Risks
Extra includes increase coupling and compile cost. Missing registration means SMT constrained transform params cannot be parsed or applied.

## Test/build signals
Compilation of the extension and parser tests for SMT transform ops validate this header.
