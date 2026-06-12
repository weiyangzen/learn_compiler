# Research: sources/llvm-project/mlir/lib/Dialect/Math/Transforms/PolynomialApproximation.cpp

## Purpose

`PolynomialApproximation.cpp` defines MLIR rewrite-pattern population for replacing selected `math` dialect operations with fast polynomial, rational, bit-level, and target-intrinsic approximations. The file is intended for lowering pipelines that prefer inline arithmetic approximations over runtime library calls.

## Important APIs/data structures

- `VectorShape` records vector sizes plus scalable-dimension flags so scalar constants can be broadcast into matching vector types.
- `broadcast(Type, shape)` and `broadcast(builder, value, shape)` adapt scalar types/values to scalar or vector operands.
- `handleMultidimensionalVectors` reshapes n-D vectors into fixed-width 1-D slices for approximations that require ISA-specific vector widths, then stitches the result back together.
- Constant helpers include `boolCst`, `floatCst`, `f32Cst`, `i32Cst`, and `f32FromBits`.
- Numeric helpers include `min`, `max`, `clamp`, `frexp`, `exp2I32`, `makePolynomialCalculation`, and `clampWithNormals`.
- `ReuseF32Expansion<T>` inserts `ExtFOp`/original op/`TruncFOp` wrappers so lower-precision operations can reuse f32-only expansions when legal.
- Approximation patterns cover `AtanOp`, `Atan2Op`, `TanhOp`, `LogOp`, `Log2Op`, `Log1pOp`, `AsinOp`, `AcosOp`, `ErfOp`, `ErfcOp`, `ExpOp`, `ExpM1Op`, `SinOp`, `CosOp`, `CbrtOp`, and optionally `RsqrtOp`.
- Public population functions are `populatePolynomialApproximateTanhPattern`, `populatePolynomialApproximateErfPattern`, `populatePolynomialApproximateErfcPattern`, `populateMathF32ExpansionPatterns`, and `populateMathPolynomialApproximationPatterns`.

## Control Flow

Rewrite population is predicate-driven. `populateMathPolynomialApproximationPatterns(patterns, options)` first registers f32-reuse fallback patterns for a subset of math ops, then registers the actual polynomial approximations for supported operations. If `MathPolynomialApproximationOptions::enableAvx2` is true, it additionally registers f32 expansion and approximation for `math.rsqrt`.

Each `matchAndRewrite` validates element type and shape constraints, builds replacement IR with `ImplicitLocOpBuilder`, and replaces the original op. Most patterns create constants, range-reduce the operand, evaluate Horner-form polynomials with `math::FmaOp`, and use `arith::SelectOp` masks for special cases. Some patterns intentionally create other math ops, such as `Log1p` using `math.log`, `ExpM1` using `math.exp` and `math.log`, and `Acos` using `math.asin`, expecting later greedy application to approximate those if enabled.

`RsqrtApproximation` is distinct because it requires vector f32 inputs whose innermost dimension is divisible by 8. It uses `handleMultidimensionalVectors` to feed 1-D chunks into `x86::avx::RsqrtOp`, then performs one Newton-Raphson refinement for positive normal inputs.

## Dependencies

The implementation depends on `arith`, `math`, `vector`, and `x86` dialect ops, `PatternRewriter`, `RewritePatternSet`, dialect conversion headers, vector utilities, indexing utilities, MLIR type utilities, and LLVM helpers such as `ArrayRef`, `STLExtras`, `MathExtras`, and `llvm::numbers`. It assumes generated declarations from `mlir/Dialect/Math/Transforms/Approximation.h` and `Passes.h` expose the population APIs and option type used by callers.

## Integration Points

The file integrates with Math transform passes and conversion pipelines by contributing rewrite patterns rather than defining a standalone pass in this source. Downstream passes can call the population APIs with a predicate to select which op names are approximated. It also integrates with FMA-aware lowering because many approximations emit `math.fma`, and with x86-specific lowering when AVX2 rsqrt approximation is enabled.

The F32 reuse path is an integration bridge for f16 and other sub-f32 float element types. It only applies to same-operand/result-type ops whose element width is below 32 bits and whose f32-shaped clone can be constructed.

## Risks

Accuracy and special-value behavior are operation-specific and not uniformly identical to libm. Several approximations clamp inputs, flush denormals, or use branchless selection for NaN/infinity handling. `SinAndCosApproximation` uses simple range reduction with f32 constants, so large-magnitude inputs may lose precision. `RsqrtApproximation` is tied to AVX vector width and rejects unsupported shapes. Patterns that emit other `math` ops depend on the rewrite driver and enabled pattern set to avoid leaving partially approximated IR when callers expected full expansion.

Type handling is conservative but subtle: broadcasts must preserve vector shape, scalable flags must be kept when constructing vectors, and `insertCasts` assumes all operands/results match the original type. Bit-level helpers such as `frexp` and `exp2I32` assume f32/i32 layout semantics.

## Test/build signals

Build signals include successful compilation of the Math transform library with dependencies on `MLIRArith`, `MLIRMath`, `MLIRVector`, and `MLIRX86Vector`. Unit or FileCheck tests should show selected `math.*` ops rewritten into `arith`, `math.fma`, `vector`, and optional `x86.avx.rsqrt` operations, with unsupported types producing match failures rather than invalid IR. Numerical tests should compare representative scalar and vector values, special values, f16 fallback behavior, multidimensional vector rsqrt shapes, and AVX2-disabled behavior.
