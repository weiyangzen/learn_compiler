# Research: sources/llvm-project/mlir/lib/Dialect/Math/Transforms/SincosFusion.cpp

## Purpose

`SincosFusion.cpp` implements a Math dialect pass that fuses matching `math.sin` and `math.cos` operations into a single `math.sincos` operation. The transformation avoids computing sine and cosine independently when both results are needed for the same operand.

## Important APIs/data structures

- `SincosFusionPattern` is an `OpRewritePattern<math::SinOp>`.
- `math::SinOp`, `math::CosOp`, and `math::SincosOp` are the dialect operations being matched and produced.
- `arith::FastMathFlags` is used to require matching fastmath semantics before fusion.
- `MathSincosFusionPass` derives from the generated `math::impl::MathSincosFusionPassBase`.
- `RewritePatternSet`, `PatternRewriter`, `GreedyRewriteConfig`, and `applyPatternsGreedily` drive the transformation.

## Control Flow

The pass registers `SincosFusionPattern` and runs it greedily on the current operation. The pattern triggers on a `math.sin`, scans all `math.cos` operations in the same block, and selects the first `cos` with the same operand and identical fastmath flags. It inserts `math.sincos` before whichever of the two original ops appears first in the block, then replaces the sine user with `sincos.getSin()` and the cosine user with `sincos.getCos()`.

## Dependencies

The file depends on Math dialect op definitions, generated Math transform pass declarations from `Passes.h.inc`, MLIR pattern rewriting, and the greedy rewrite driver. It also uses the Arith fastmath flag type through the Math op accessors.

## Integration Points

This pass integrates into Math transform pipelines as `MathSincosFusionPass`. It is most useful before lowerings that can map `math.sincos` to a combined intrinsic or runtime entry point. It preserves block order by inserting before the earlier original operation, which keeps the new op dominating both replacement uses inside the same block.

## Risks

The search is block-local and linear over `math.cos` operations in the block for each matched sine. It does not inspect dominance outside the block, nor does it try to fuse a cosine when only a matching sine appears later through region control flow. Exact fastmath equality is required; otherwise semantically different flags are not fused. Because the pattern replaces both ops, uses must be dominated by the insertion point, which is why it inserts at the earlier of the two operations.

## Test/build signals

Build signals include successful generation and inclusion of the Math pass base from `Passes.h.inc`. Tests should show `math.sin` plus same-block `math.cos` on the same operand becoming one `math.sincos`, with both result uses preserved. Negative tests should cover different operands, different fastmath flags, and operations in separate blocks.
