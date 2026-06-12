# Research: sources/llvm-project/mlir/test/tblgen-to-irdl/CMathDialect.td

## Purpose
This TableGen test verifies that `tblgen-to-irdl` can translate a small complex-math dialect from ODS to IRDL. It focuses on a custom type with a floating element constraint and operations that use that type.

## Important APIs/data structures
- `CMath_Dialect` defines the `cmath` dialect.
- `CMath_Type` and `CMath_Op` are helper classes wrapping `TypeDef` and `Op`.
- `f32Orf64Type` is an `Or` predicate over `F32` and `F64`.
- `CMath_ComplexType` defines the `!complex` type mnemonic and parameter.
- `CMath_IdentityOp`, `CMath_MulOp`, and `CMath_NormOp` test result-only, operand/result, and `AnyType` operand conversion.

## Control flow
The file is executed by `tblgen-to-irdl` with `--gen-dialect-irdl-defs --dialect=cmath`. FileCheck validates the emitted IRDL dialect, type, operand, and result constraints in declaration order.

## Dependencies
It includes `mlir/IR/OpBase.td` and `mlir/IR/AttrTypeBase.td`. It depends on the `tblgen-to-irdl` tool and IRDL textual output conventions.

## Integration points
This test connects ODS dialect/type/op definitions to the IRDL generator. It verifies that ODS type constraints become `irdl.base`, `irdl.any`, operands, and results in the generated IRDL.

## Risks
The expected IRDL text is tightly matched with `CHECK-NEXT`, so harmless formatting or ordering changes in the generator can break the test. The C++ predicate strings in the type constraint may also be sensitive to renamed MLIR C++ type classes.

## Test/build signals
The `RUN` line pipes `tblgen-to-irdl` output to FileCheck. Passing signals include `irdl.dialect @cmath`, `irdl.type @"!complex"`, and expected operation bodies for `identity`, `mul`, and `norm`.
