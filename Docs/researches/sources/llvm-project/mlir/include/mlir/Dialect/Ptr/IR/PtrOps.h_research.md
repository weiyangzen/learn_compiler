# Research: sources/llvm-project/mlir/include/mlir/Dialect/Ptr/IR/PtrOps.h

## Purpose
Public C++ header exposing generated pointer dialect operation classes.

## Important APIs/Data Structures
Includes bytecode op interface support, pointer attributes, dialect, types, op definitions, infer-type interface, side-effect interface, and view-like interface. It defines `GET_OP_CLASSES` and includes `PtrOps.h.inc`.

## Control Flow
No runtime control flow is in the wrapper. Generated operation class declarations are selected by macro expansion.

## Dependencies
Depends on `PtrAttrs.h`, `PtrDialect.h`, `PtrTypes.h`, and operation interfaces used by generated classes.

## Integration Points
Clients include this file to build, inspect, parse, print, verify, or transform pointer dialect operations such as loads, stores, pointer casts, pointer arithmetic, gather/scatter, and metadata extraction.

## Risks
Generated classes rely on all included interfaces being available. If `PtrOps.td` gains a trait without adding the corresponding include here, downstream compilation fails.

## Test/Build Signals
Compilation of pointer dialect libraries and tools verifies the wrapper. Operation parser/printer, verifier, folder, and memory-effect tests validate generated operation classes.
