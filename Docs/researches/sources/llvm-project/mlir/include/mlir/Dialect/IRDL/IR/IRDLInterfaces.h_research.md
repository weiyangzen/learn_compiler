# Research: sources/llvm-project/mlir/include/mlir/Dialect/IRDL/IR/IRDLInterfaces.h

## Purpose
Declares the public C++ include surface for IRDL operation interfaces used to obtain runtime verifiers from IRDL constraint operations.

## Important APIs/data structures
The header includes generated `IRDLInterfaces.h.inc`. It forward declares `irdl::TypeOp` and `irdl::AttributeOp`, and pulls in verifier-related types through `IRDLVerifiers.h`.

## Control flow
Clients include this header to query generated op interfaces. Interface methods return verifier objects that evaluate IRDL constraints against dynamic type and attribute definitions.

## Dependencies
Includes IRDL verifiers, builtin attributes, diagnostics, extensible dialect support, op implementation, types, and `<optional>`.

## Integration points
`IRDL.h` includes this file before generated op declarations. `IRDLInterfaces.td` defines the interfaces whose generated declarations are included here.

## Risks
The generated interfaces depend on dynamic verifier classes and maps keyed by `TypeOp`/`AttributeOp`; include or namespace drift can break interface signatures. Returning `nullptr` on verifier creation failure must be handled by callers.

## Test/build signals
Build should produce `IRDLInterfaces.h.inc` and compile users of the generated interfaces. Verifier tests should exercise successful and failed constraint verifier construction.
