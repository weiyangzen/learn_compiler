# Research: sources/llvm-project/mlir/lib/Conversion/ArithAndMathToAPFloat/MathToAPFloat.cpp

## Purpose

This file rewrites selected `math` dialect floating-point operations into APFloat runtime helper calls. It covers absolute value, finite/inf/NaN/normal predicates, and fused multiply-add, including scalarization of vector operands.

## Important APIs/data structures

- `MathToAPFloatConversionPass` is the generated pass implementation from `GEN_PASS_DEF_MATHTOAPFLOATCONVERSIONPASS`.
- `AbsFOpToAPFloatConversion` lowers `math::AbsFOp` to `_mlir_apfloat_abs`.
- `IsOpToAPFloatConversion` is a template for `math::IsFiniteOp`, `math::IsInfOp`, `math::IsNaNOp`, and `math::IsNormalOp`, mapping them to `_mlir_apfloat_isfinite`, `_mlir_apfloat_isinfinite`, `_mlir_apfloat_isnan`, and `_mlir_apfloat_isnormal`.
- `FmaOpToAPFloatConversion` lowers `math::FmaOp` to `_mlir_apfloat_fused_multiply_add`.

## Control Flow

Patterns first validate supported scalar or vector integer/float types through `checkPreconditions`. For scalar lowering, operands are bitcast to integer values of the same width, zero-extended to i64, combined with the APFloat semantics code, and passed to a runtime function declaration created by `lookupOrCreateFnDecl`.

`AbsFOpToAPFloatConversion` and `IsOpToAPFloatConversion` use `forEachScalarValue` to handle both scalars and vectors uniformly. Predicate helpers return i1 results. `FmaOpToAPFloatConversion` handles scalar and vector FMA explicitly: vector operands are decomposed with `vector::ToElementsOp`, each element calls the runtime function, and results are reassembled with `vector::FromElementsOp`. The pass applies patterns through `walkAndApplyPatterns` and uses a scoped diagnostic handler to signal pass failure on errors.

## Dependencies

The file depends on `Utils.h`, the Math dialect, Func dialect and function utilities, Vector dialect, pattern matching, verifier/diagnostic support, and walk pattern rewrite infrastructure. It also uses Arith ops indirectly through utility-generated bitcasts, extensions, truncations, and constants.

## Integration Points

The conversion inserts or reuses APFloat runtime declarations in the operation's symbol table and emits `func::CallOp` calls. It is intended to run before lowering Func/Vector/Arith to lower-level dialects and before linking with an APFloat runtime implementation.

## Risks

- Runtime symbol names and signatures must remain synchronized with the APFloat runtime library.
- Vector FMA has a bespoke scalarization path, so it must stay consistent with `forEachScalarValue` behavior used by the other math conversions.
- Unsupported bit widths or non-int/float element types fail by design.
- The file name comment contains a spelling typo in the banner, but it has no behavioral effect.

## Test/build signals

The build target is `MLIRMathToAPFloat`. Tests should verify call insertion for abs, isfinite, isinf, isnan, isnormal, and FMA; scalar and vector behavior; correct APFloat semantics constants; and failure when preconditions or existing function declarations are invalid.
