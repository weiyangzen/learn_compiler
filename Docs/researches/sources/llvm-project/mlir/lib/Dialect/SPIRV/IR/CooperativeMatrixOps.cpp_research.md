# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/CooperativeMatrixOps.cpp

## Purpose

`CooperativeMatrixOps.cpp` implements custom verification for SPIR-V KHR cooperative matrix load, store, and multiply-add operations.

## Important APIs/data structures

- `verifyCoopMatrixAccess()` checks pointer pointee type, memory operand compatibility, and alignment attribute consistency for cooperative matrix load/store.
- `KHRCooperativeMatrixLoadOp::verify()` and `KHRCooperativeMatrixStoreOp::verify()` delegate memory access validation.
- `KHRCooperativeMatrixMulAddOp::verify()` validates cooperative matrix use roles, scopes, dimensions, and matrix operand restrictions.
- Key types and enums include `PointerType`, `ScalarType`, `VectorType`, `CooperativeMatrixType`, `MemoryAccessAttr`, and `CooperativeMatrixUseKHR`.

## Control Flow

Load/store verification checks that the pointer points to a scalar or vector type, rejects incompatible `MakePointerAvailable` or `MakePointerVisible` memory operands for the specific operation, and enforces that `Aligned` and an alignment value appear together. Multiply-add verification casts A, B, and C operands to cooperative matrix types, requires MatrixA/MatrixB/MatrixAcc roles, ensures all scopes match, checks M/N/K dimension compatibility, and requires integer element types when matrix operands are present.

## Dependencies

The file depends on SPIR-V parsing utilities, SPIR-V attributes, enums, ops, and LLVM STL extras.

## Integration Points

These methods attach to generated cooperative matrix operation classes in the SPIR-V dialect. They rely on ODS for basic operand typing and perform extension-specific semantic checks before later VCE or target-environment validation.

## Risks

Some spec checks are explicitly TODOs, such as validating the memory object behind a pointer and `NonPrivatePointer` requirements for `MakePointer*`. The multiply-add verifier does not check all client-API element-type constraints, so complete legality still depends on target environment and downstream validation.

## Test/build signals

Tests should reject invalid cooperative matrix roles, scope mismatch, M/N/K dimension mismatch, non-integer matrix operands when operand flags are present, bad memory access/alignment combinations, and incompatible pointer visibility/availability flags. Build signal is successful compilation into `MLIRSPIRVDialect`.
