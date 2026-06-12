# Research: sources/llvm-project/mlir/lib/Dialect/Math/Transforms/UpliftToFMA.cpp

## Purpose

`UpliftToFMA.cpp` rewrites eligible floating-point multiply-add expression trees from `arith` dialect operations into `math.fma`. It provides both a pass and a pattern-population API for pipelines that want to recover fused multiply-add semantics before target lowering.

## Important APIs/data structures

- `isValidForFMA(Op)` checks that an op has the `arith::FastMathFlags::contract` bit.
- `UpliftFma` is an `OpRewritePattern<arith::AddFOp>`.
- `math::FmaOp` is the replacement operation.
- `populateUpliftToFMAPatterns(RewritePatternSet &patterns)` exposes the rewrite outside the pass.
- `MathUpliftToFMA` derives from generated `math::impl::MathUpliftToFMABase`.

## Control Flow

The rewrite matches an `arith.addf` only when the add has the `contract` fastmath flag. It then checks whether either add operand is defined by an `arith.mulf`; the other add operand becomes the addend `c`. The matched multiply must also have `contract`. The replacement `math.fma` takes the multiply operands as `a` and `b`, the other add operand as `c`, and the bitwise intersection of add and multiply fastmath flags.

The pass registers the same pattern through `populateUpliftToFMAPatterns` and applies it greedily to the operation being transformed.

## Dependencies

The file depends on Arith and Math dialect IR, generated Math transform pass declarations, MLIR pattern rewriting, and the greedy rewrite driver. It relies on `arith.addf` and `arith.mulf` fastmath accessors being available.

## Integration Points

The pattern can be used directly by any pass that owns a `RewritePatternSet`, while `MathUpliftToFMA` provides the standalone pass form. It is useful before math or LLVM lowering stages that can exploit a first-class FMA operation. The transform consumes only expression shapes where the multiply is the defining operation of an add operand; it does not perform reassociation or common-subexpression analysis.

## Risks

Correctness depends on the `contract` flag being present on both operations. Rewriting without that flag could alter floating-point rounding behavior, so the conservative check is essential. If a matched multiply has other uses, the original multiply is not erased directly by this pattern; later canonicalization or DCE must clean it up if unused. The pattern handles only `addf(mulf(a,b), c)` and `addf(c, mulf(a,b))`, not subtract, negated multiply, or deeper reassociated forms.

## Test/build signals

Tests should verify that contracted `arith.mulf` plus contracted `arith.addf` becomes `math.fma`, that the addend order is preserved for both operand orders, and that fastmath flags on the result are the intersection of the input flags. Negative tests should cover missing `contract` on either op and add operations with no multiply operand.
