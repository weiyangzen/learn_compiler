# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVTosaTypes.td

## Purpose

This TableGen file defines the type, tensor, attribute, and predicate constraints used by SPIR-V Arm/TOSA extension operations. It is the constraint library behind `SPIRVTosaOps.td`.

## Important APIs/Data Structures

- Scalar unions define allowed integer and floating-point families, including 8/16/32/64-bit integers, `f16`, `f32`, `bf16`, and FP8 extension types.
- `RankedTensorArmOf` and `TensorArmRankOf` build constraints for `!spirv.arm.tensor` types with allowed element types and ranks.
- Numerous named tensor constraints cover common TOSA cases: 1D zero-point tensors, 3D/4D/5D input tensors, boolean tensors, integer output tensors, and result tensors up to rank 6.
- Attribute constraints cover axes, booleans, scalar constants, 1D dense i32 tensor attributes of fixed lengths, positive/non-negative integer element arrays, and dense element attributes with tensor-arm types.
- Structural constraints include shape/rank predicates for reductions, broadcasting, convolution, pooling, matmul, FFT/RFFT result structs, gather/scatter, resize, and variadic inputs.
- Quantization and numeric predicates cover accumulator type implications, clamp bound ordering and NaN handling, table sizes, rescale scale widths, and per-channel tensor lengths.

## Control Flow

The file has no executable control flow. It composes TableGen `Pred`, `PredOpTrait`, `ConfinedAttr`, `AnyTypeOf`, and custom predicate strings. During op verification, these predicates are evaluated against operation operands, result types, and attributes.

## Dependencies

- Includes `mlir/IR/CommonAttrConstraints.td` for common attribute constraints.
- Includes `mlir/Dialect/SPIRV/IR/SPIRVBase.td` for SPIR-V scalar types, Arm tensor type predicates, struct types, enum attributes, and base predicate helpers.
- Depends on generated predicate support in MLIR TableGen and C++ verification code.

## Integration Points

`SPIRVTosaOps.td` imports this file and uses its constraints throughout TOSA op declarations. Any change here can affect parsing, verification, and generated documentation for many TOSA ops. The custom predicates also couple to `TensorArmType`, `StructType`, shaped type utilities, and TOSA extension enum attributes.

## Risks

- Predicate strings are C++ snippets embedded in TableGen; syntax or API drift can break generated verifier compilation.
- Shape rules often account for dynamic dimensions, broadcasting, and one-valued dimensions; small predicate errors can reject valid models or accept invalid ones.
- Attribute constraints for positive/non-negative dense tensors must match the custom parser/printer syntax used by TOSA ops.
- FP8 and BF16 support depends on base SPIR-V type definitions and target capabilities being consistent.
- Because many ops reuse these constraints, a broad constraint change has high blast radius.

## Test/Build Signals

Build signals include successful TableGen generation and compilation of generated verifier code using these predicates. Behavioral tests should cover representative valid and invalid TOSA tensor ranks, element types, shape relationships, dense tensor attributes, accumulator type choices, clamp bounds, quantization scale/zero-point shapes, and FFT/matmul/convolution shape formulas.
