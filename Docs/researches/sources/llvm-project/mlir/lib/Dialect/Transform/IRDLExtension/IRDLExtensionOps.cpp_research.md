# Research: sources/llvm-project/mlir/lib/Dialect/Transform/IRDLExtension/IRDLExtensionOps.cpp

## Purpose
This file implements IRDL extension transform operations. The main operation, `IRDLCollectMatchingOp`, uses an embedded IRDL operation definition to collect payload operations matching a dynamically constructed IRDL verifier.

## Important APIs/data structures
- Generated operation classes are included from `IRDLExtensionOps.cpp.inc`.
- `IRDLCollectMatchingOp::apply` creates an IRDL verifier using `irdl::createVerifier`.
- `TransformState` supplies root payload operations and `TransformResults` receives matched operations.
- `getEffects` declares read-only handle use, produced result handles, and read-only payload access.
- `verify` enforces a single `irdl::DialectOp` in the body, exactly one `irdl::OperationOp`, and no IRDL type or attribute definitions.

## Control flow
- The operation extracts the embedded `irdl::DialectOp` and its single `irdl::OperationOp`.
- It builds a verifier with empty dynamic type and attribute definition maps.
- A temporary diagnostic handler suppresses verifier diagnostics while each payload operation under each root is walked.
- Operations for which the verifier succeeds are appended to the matched list.
- The matched result handle is set to the collected operations.

## Dependencies
- IRDL dialect operations and IRDL verifier utilities.
- Transform interfaces and side-effect interfaces.
- MLIR diagnostics and extensible dialect support.
- LLVM STL extras.

## Integration points
- Extends Transform dialect matching with IRDL-defined structural operation constraints.
- Consumed by the transform interpreter through the standard `TransformOpInterface` apply/effects path.
- Requires the registration provided by `IRDLExtension.cpp`.

## Risks
- Current support is intentionally narrow: one IRDL operation, no IRDL types, and no IRDL attributes.
- Diagnostics are suppressed during matching, so debugging failed matches depends on surrounding transform diagnostics rather than raw IRDL verifier output.
- The body verifier assumes the body and nested operation shape before `apply` runs; malformed IRDL can otherwise lead to invalid casts.

## Test/build signals
- Build signal is the IRDL extension library compiling with generated op classes.
- Tests should cover successful matching, no-match behavior, rejection of multiple IRDL operations, rejection of non-IRDL body operations, and unsupported type/attribute definitions.
