# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/CastOps.cpp

## Purpose

`CastOps.cpp` implements custom verification for SPIR-V conversion, bitcast, and pointer cast operations. It enforces SPIR-V type compatibility rules that are too specific for generic ODS constraints.

## Important APIs/data structures

- `verifyCastOp()` is the shared helper for scalar/vector numeric cast shape checks.
- `BitcastOp::verify()` checks bit-width equivalence across scalar, vector, and pointer/integer cases.
- Pointer conversions include `ConvertPtrToUOp`, `ConvertUToPtrOp`, `PtrCastToGenericOp`, `GenericCastToPtrOp`, and `GenericCastToPtrExplicitOp`.
- Numeric conversions include `ConvertFToSOp`, `ConvertFToUOp`, `ConvertSToFOp`, `ConvertUToFOp`, `FConvertOp`, `SConvertOp`, and `UConvertOp`.

## Control Flow

Verifier methods dispatch by operation class. Numeric casts validate scalar/vector structure, element categories, and component counts through the shared helper. `BitcastOp` compares source and result bit widths, including vector element counts and pointer-width assumptions. Pointer cast verifiers check storage-class transitions and pointee type compatibility for generic and explicit conversions.

## Dependencies

The file depends on generated SPIR-V ops, parsing utilities, SPIR-V op utilities, MLIR type casting, and LLVM `TypeSwitch`.

## Integration Points

These methods attach to generated SPIR-V cast op classes inside `MLIRSPIRVDialect`. They integrate with SPIR-V pointer types, scalar/vector type classification, storage classes, and availability/capability checks provided elsewhere.

## Risks

Bit-width and storage-class checks are subtle because SPIR-V has target-dependent pointer widths and distinct generic pointer rules. If vector/scalar shape checks become inconsistent with ODS definitions, valid casts may be rejected or invalid casts may pass. Pointer cast verifiers assume operand/result types are already constrained by ODS.

## Test/build signals

Tests should cover bitcast width mismatches, scalar-to-vector rejection, vector component mismatch, legal and illegal generic pointer casts, pointer/integer conversions, and signed/unsigned/float conversion type categories. Build signal is successful compilation into `MLIRSPIRVDialect`.
