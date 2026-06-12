# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVBitOps.td

## Purpose

`SPIRVBitOps.td` defines MLIR SPIR-V dialect operations corresponding to the SPIR-V specification's bit instructions. It provides reusable TableGen base classes for bitwise binary operations, bit-field extraction operations, bitwise unary operations, and shift operations, then declares the concrete `spirv.*` bit ops such as `BitCount`, `BitFieldInsert`, `BitFieldSExtract`, `BitFieldUExtract`, `BitReverse`, `BitwiseAnd`, `BitwiseOr`, `BitwiseXor`, `ShiftLeftLogical`, `ShiftRightArithmetic`, `ShiftRightLogical`, and `Not`.

The file is focused on operation declaration: operand/result type constraints, traits, availability metadata, assembly formats, verifier/folder flags, and documentation derived from SPIR-V semantics.

## Important APIs and Data Structures

The reusable operation classes are:

- `SPIRV_BitBinaryOp`, derived from `SPIRV_BinaryOp`, for integer scalar/vector binary bitwise operations. It adds `Pure` and `SameOperandsAndResultType`, accepts optional extra traits, and prints as `operands attr-dict : type($result)`.
- `SPIRV_BitFieldExtractOp`, derived from `SPIRV_Op`, for signed and unsigned bit-field extraction. It uses `Pure` and `AllTypesMatch<["base", "result"]>`, takes `base`, `offset`, and `count`, and produces `result`.
- `SPIRV_BitUnaryOp`, derived from `SPIRV_UnaryOp`, for integer scalar/vector unary operations. It adds `Pure` and `SameOperandsAndResultType`.
- `SPIRV_ShiftOp`, derived from `SPIRV_BinaryOp`, for shift operations where the base/result type must match but the shift amount type may have a different integer bit width. It adds `Pure`, `SameOperandsAndResultShape`, and `AllTypesMatch<["operand1", "result"]>`, uses a custom assembly format with both operand types, and enables a verifier.

The concrete operations are:

- `SPIRV_BitCountOp`: counts set bits per scalar/vector component.
- `SPIRV_BitFieldInsertOp`: inserts low bits from `insert` into `base` using scalar integer `offset` and `count`; base, insert, and result types match.
- `SPIRV_BitFieldSExtractOp`: extracts a bit field with sign extension.
- `SPIRV_BitFieldUExtractOp`: extracts a bit field with zero extension.
- `SPIRV_BitReverseOp`: reverses bits within each integer component.
- `SPIRV_BitwiseAndOp`, `SPIRV_BitwiseOrOp`, `SPIRV_BitwiseXorOp`: commutative binary bitwise ops, usable in spec constants, and folder-enabled.
- `SPIRV_ShiftLeftLogicalOp`, `SPIRV_ShiftRightArithmeticOp`, `SPIRV_ShiftRightLogicalOp`: shift ops usable in spec constants and folder-enabled.
- `SPIRV_NotOp`: bitwise complement, usable in spec constants, and folder-enabled.

Availability is explicit for bit-field insert/extract and bit reverse: SPIR-V 1.0 through 1.6, no extension requirement, and capability requirement of either `BitInstructions` or `Shader`. Other ops inherit availability from `SPIRV_Op` unless their definitions elsewhere or generated metadata add further constraints.

## Control Flow

This file does not implement executable algorithms. Its control flow is the TableGen expansion path from generic classes to concrete operation definitions.

The generation pattern is:

1. Include `SPIRVBase.td` for the dialect, op bases, type constraints, availability classes, capability enum cases, and common traits.
2. Include side-effect interfaces so pure operations can use MLIR side-effect traits.
3. Define four local helper classes that specialize common SPIR-V op bases for bit operations.
4. Define each concrete operation with summary, description, optional availability, operands/results, assembly format inherited or overridden from its class, and verifier/folder settings.

For parsing and printing, most bit ops use declarative `assemblyFormat`. Binary bitwise ops print both operands and one result type because operands/results are all the same type. Shift ops print both base and shift types because only the base/result type must match; the shift amount can differ in integer width while preserving scalar/vector shape. Bit-field insert/extract print base, offset, and count types because offset/count are scalar integers independent of the base vector/scalar type.

## Dependencies

The file directly includes:

- `mlir/Dialect/SPIRV/IR/SPIRVBase.td`, which supplies the `SPIRV_Op`, `SPIRV_UnaryOp`, `SPIRV_BinaryOp`, availability helpers, type constraints, enum cases, traits, and dialect namespace.
- `mlir/Interfaces/SideEffectInterfaces.td`, which supplies side-effect modeling used by the `Pure` trait.

It depends on SPIR-V integer type constraints such as `SPIRV_Integer` and `SPIRV_ScalarOrVectorOf<SPIRV_Integer>`. It also depends on shared traits such as `SignedOp`, `UnsignedOp`, `Commutative`, `UsableInSpecConstantOp`, `SameOperandsAndResultType`, `SameOperandsAndResultShape`, and `AllTypesMatch`.

Folder and verifier flags imply C++ integration in the SPIR-V dialect implementation. Folder-enabled ops need corresponding generated or handwritten folding support. `SPIRV_ShiftOp` sets `hasVerifier = 1`, so shift operations require verifier implementation beyond ODS type checks.

## Integration Points

The operation records generated from this file integrate with the SPIR-V dialect operation set exposed through `SPIRVOps.h` and related generated headers. Their names map to SPIR-V binary opcodes through the default `SPIRV_Op` rule, where MLIR mnemonic `BitwiseAnd` maps to SPIR-V opcode name `OpBitwiseAnd`, and similarly for shift, bit-field, reverse, count, and not instructions.

Availability metadata integrates with target environment legality checks. The bit-field and bit-reverse ops explicitly require `SPIRV_C_BitInstructions` or `SPIRV_C_Shader`, which are defined in `SPIRVBase.td`.

The `UsableInSpecConstantOp` trait marks relevant bitwise, shift, and not operations as valid for SPIR-V spec constant expression contexts. `Pure` and side-effect modeling allow canonicalization, CSE, folding, and other MLIR transformations to treat these operations as side-effect-free.

Serialization integration is inherited from `SPIRV_Op`: concrete ops have direct SPIR-V opcodes by default and are eligible for autogenerated serializer/deserializer methods unless overridden.

## Risks

The main semantic risk is under-verification. `SPIRV_BitFieldInsertOp` and `SPIRV_BitFieldExtractOp` set `hasVerifier = 0`, so their ODS constraints check type categories and matching base/result types but do not enforce dynamic semantic conditions such as `offset + count` staying within component width. The SPIR-V spec treats out-of-range cases as undefined, but invalid or surprising IR may still pass local verification.

Shift operations rely on a custom verifier. Their ODS traits ensure matching shape and base/result type, but the verifier must correctly reject illegal scalar/vector shape combinations or type mismatches that traits do not cover. Constant shift amounts greater than or equal to component bit width are semantically undefined; whether they are rejected or left undefined depends on verifier/folder policy outside this file.

Availability consistency is another risk. Some operations explicitly declare capability alternatives while others inherit `SPIRV_Op` defaults. If an op should require `BitInstructions`, `Shader`, or another capability but lacks an explicit availability list, target-environment verification may be too permissive.

Folder-enabled operations must preserve SPIR-V semantics around signed arithmetic shift, unsigned shift amount interpretation, vector lane-wise behavior, and undefined overshift/bit-field cases. Incorrect folding could create wrong constants even when the TableGen operation shape is valid.

## Test and Build Signals

Basic build signals include successful TableGen generation for SPIR-V bit ops, successful compilation of generated op declarations/definitions, and no missing verifier or folder symbols for ops with `hasVerifier` or `hasFolder` set.

Parser/printer tests should cover scalar and vector forms, especially shift operations with different base and shift integer widths, and bit-field insert/extract operations with scalar `offset` and `count`. Verifier tests should cover invalid type shape combinations for shifts, mismatched base/insert/result types for bit-field insert, and invalid non-integer operand/result types.

Canonicalization or folding tests should cover `BitwiseAnd`, `BitwiseOr`, `BitwiseXor`, `ShiftLeftLogical`, `ShiftRightArithmetic`, `ShiftRightLogical`, and `Not`, including vector constants where supported. Serialization/deserialization tests should round-trip the corresponding SPIR-V opcodes listed in `SPIRVBase.td`, including `OpBitwiseAnd`, `OpBitwiseOr`, `OpBitwiseXor`, `OpNot`, `OpShiftLeftLogical`, `OpShiftRightArithmetic`, `OpShiftRightLogical`, `OpBitFieldInsert`, `OpBitFieldSExtract`, `OpBitFieldUExtract`, `OpBitReverse`, and `OpBitCount`.
