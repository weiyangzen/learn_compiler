# Research: sources/llvm-project/mlir/include/mlir/Dialect/UB/IR/UBOps.h

## Purpose
Provides the main C++ include facade for UB dialect operations, attributes, attr interfaces, and dialect class.

## Important APIs/data structures
Includes bytecode, dialect, op implementation, side-effect interfaces, generated `UBOpsInterfaces.h.inc`, generated attr classes through `GET_ATTRDEF_CLASSES`, generated op classes through `GET_OP_CLASSES`, and generated `UBOpsDialect.h.inc`.

## Control flow
No local runtime logic. It controls generated include ordering so interfaces are available before attrs and ops, and the dialect declaration appears after generated classes.

## Dependencies
Depends on generated outputs from `UBOps.td` and `UBOpsInterfaces.td`.

## Integration points
Included by code that registers, constructs, matches, or rewrites UB dialect operations such as `ub.poison` and `ub.unreachable`.

## Risks
Include order is important for generated classes that implement interfaces. Missing generated targets in build dependencies can break parallel compilation.

## Test/build signals
Compilation of UB dialect libraries and clients including this header is the key signal. Parser/printer tests for UB ops and attrs indirectly validate the generated declarations.
