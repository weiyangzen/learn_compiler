# Research: sources/llvm-project/mlir/lib/Conversion/ArithAndMathToAPFloat/ArithToAPFloat.cpp

## Purpose

This file rewrites selected `arith` floating-point and integer/float conversion operations into calls to APFloat runtime helper functions. The conversion lets MLIR preserve APFloat semantics through explicit runtime calls, including vector scalarization for vector operands/results.

## Important APIs/data structures

- `ArithToAPFloatConversionPass` is the generated pass implementation from `GEN_PASS_DEF_ARITHTOAPFLOATCONVERSIONPASS`.
- `lookupOrCreateBinaryFn` creates or validates `_mlir_apfloat_<name>` declarations with `(i32 semantics, i64 lhsBits, i64 rhsBits) -> i64`.
- `BinaryArithOpToAPFloatConversion` handles `AddFOp`, `SubFOp`, `MulFOp`, `DivFOp`, `RemFOp`, min/max variants.
- `FpToFpConversion`, `FpToIntConversion`, and `IntToFpConversion` lower casts through `_mlir_apfloat_convert`, `_mlir_apfloat_convert_to_int`, and `_mlir_apfloat_convert_from_int`.
- `CmpFOpToAPFloatConversion` lowers floating comparison through `_mlir_apfloat_compare` and reconstructs MLIR comparison predicates from `llvm::APFloat::cmpResult`.
- `UnaryFloatOpToAPFloatConversion` lowers unary float operations such as negation and denormal flushing.

## Control Flow

Each pattern first calls `checkPreconditions`, which rejects non-int/float scalar or vector element types and bit widths above 64. The pattern then looks up or creates the runtime function declaration in the current symbol table operation. Operands are scalarized through `forEachScalarValue`; scalar floating values are bitcast to same-width integers, zero- or sign-extended to i64 as needed, and passed with an APFloat semantics code from `getAPFloatSemanticsValue`.

Runtime call results are always represented as i64 bits for floating outputs or integer outputs up to 64 bits. The lowering truncates to the destination bit width and bitcasts back to the expected float type when needed. For vector types, every element is lowered independently and rebuilt with `vector::FromElementsOp`. The pass registers all patterns, applies them with `walkAndApplyPatterns`, and uses a scoped diagnostic handler to convert emitted errors into pass failure.

## Dependencies

The file depends on `Utils.h` for APFloat semantics, scalarization, and precondition checks; Arith, Func, and Vector dialects; function utility `lookupOrCreateFnDecl`; verifier/diagnostic support; and the walk pattern rewrite driver.

## Integration Points

The generated pass rewrites operations inside a symbol table operation where runtime declarations can be inserted. It integrates with APFloat runtime library symbols named `_mlir_apfloat_*`, with function call lowering through `func::CallOp`, and with vector dialect element extraction/reconstruction. Later lowering stages must lower Func/Vector/Arith operations and link the runtime functions.

## Risks

- Runtime function signatures are part of the ABI; mismatches in declaration shape or return type cause lookup failure or bad calls.
- All float payloads are funneled through i64, so widths above 64 are intentionally unsupported.
- Predicate reconstruction for `CmpFOp` must exactly match `arith::CmpFPredicate`, especially ordered/unordered NaN cases.
- Vector lowering expands each element independently and can increase IR size substantially for large vectors.
- The pass relies on the current operation being a valid symbol table for function declarations.

## Test/build signals

The build target is `MLIRArithToAPFloat`. Tests should check emitted `_mlir_apfloat_*` declarations and calls for binary ops, unary ops, conversions, comparisons, scalar and vector forms, signed versus unsigned integer conversions, and rejection of unsupported types or bit widths. Pass failure should be verified when helper declarations exist with incompatible signatures.
