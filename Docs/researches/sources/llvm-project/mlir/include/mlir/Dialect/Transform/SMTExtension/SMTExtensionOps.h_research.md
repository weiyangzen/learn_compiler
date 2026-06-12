# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/SMTExtension/SMTExtensionOps.h

## Purpose
Exposes generated C++ classes for SMT extension operations in the Transform dialect.

## Important APIs/data structures
Includes SMT dialect ops, bytecode support, Transform dialect/interfaces, op definition, op implementation, and generated `SMTExtensionOps.h.inc`.

## Control flow
No local execution logic. Generated classes define the SMT constraint transform operation wrappers.

## Dependencies
Depends directly on `mlir/Dialect/SMT/IR/SMTOps.h` because the extension embeds SMT dialect regions and terminators.

## Integration points
Used by the SMT extension implementation and clients inspecting `mlir::transform::smt` operations.

## Risks
Generated code must use the `mlir::transform::smt` namespace consistently with the TableGen op declaration. SMT dialect availability is required for parsing region bodies.

## Test/build signals
Compilation and parsing tests for `transform.smt.constrain_params` confirm the header and generated include ordering.
