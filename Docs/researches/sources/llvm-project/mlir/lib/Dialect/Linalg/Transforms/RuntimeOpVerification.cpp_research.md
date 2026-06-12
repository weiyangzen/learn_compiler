# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/RuntimeOpVerification.cpp

## Purpose

This file registers runtime verification external models for Linalg structured ops. The generated verification IR checks that operand runtime sizes are compatible with loop ranges composed through each operand's indexing map.

## Important APIs/data structures

- `registerRuntimeVerifiableOpInterfaceExternalModels` installs `RuntimeVerifiableOpInterface` models for all generated Linalg structured ops.
- `StructuredOpInterface<T>` implements `generateRuntimeVerification`.
- The implementation uses Linalg loop ranges, indexing maps, `cf.assert`, `scf.if`, index arithmetic, and runtime `dim` operations.

## Control Flow

For a target Linalg op, the verifier creates loop ranges and computes whether every loop has nonzero trip count. If the iteration domain is degenerate, it emits no checks. Otherwise it creates an `scf.if` guarded by the nondegenerate-domain predicate.

Inside the guarded block, loop end indices are decremented by one to represent the last accessed iteration. For each operand, the code composes starts and adjusted ends through the operand indexing map. For every operand dimension it asserts that the minimum accessed index is nonnegative and that the inferred size from the maximum accessed index fits the actual runtime dimension. Pure affine dimension expressions require equality; more complex expressions use a less-than-or-equal boundary check.

## Dependencies

The file depends on affine, arith, control-flow, index, Linalg, memref, SCF, tensor dialects, and `RuntimeVerifiableOpInterface`. Registration loads the dialects needed by the generated assertion IR.

## Integration Points

This registration lets generic runtime-verification passes ask Linalg ops to emit self-checking IR. It complements static Linalg verification by handling dynamic tensor or memref dimensions that are only known at runtime.

## Risks

The checks are conservative for complicated indexing maps and may accept cases where exact equality cannot be inferred. Degenerate iteration domains skip verification entirely. Incorrect insertion-point handling would affect surrounding IR, so the implementation explicitly moves after the generated `scf.if`.

## Test/build signals

Build signals include generated structured op list expansion and successful registration of the external model. Test signals should cover dynamic operand sizes, negative inferred indices, out-of-bounds inferred dimensions, reverse affine maps, degenerate loop domains, and dialect loading for emitted `index`, `arith`, `cf`, `scf`, `affine`, and `tensor` operations.
