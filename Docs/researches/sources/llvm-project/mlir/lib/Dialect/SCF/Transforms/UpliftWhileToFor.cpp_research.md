# Research: sources/llvm-project/mlir/lib/Dialect/SCF/Transforms/UpliftWhileToFor.cpp

## Purpose
This file recognizes simple counting `scf.while` loops and rewrites them as `scf.for` loops. The goal is to uplift while loops with canonical compare-and-increment structure into a more analyzable loop form.

## Important APIs/data structures
- `mlir::scf::upliftWhileToForLoop(RewriterBase &, scf::WhileOp)` is the main transform API.
- `UpliftWhileOp` is an `OpRewritePattern<scf::WhileOp>` wrapper.
- `populateUpliftWhileToForPatterns(RewritePatternSet &)` registers the pattern.
- `DominanceInfo` checks that upper bound and step values are defined outside the while loop.
- `arith::CmpIOp`, `arith::AddIOp`, and arithmetic reconstruction ops identify bounds and compute final induction values.

## Control Flow
The transform requires the while before-region body to contain exactly one non-terminator op, an integer compare whose result is the condition. All before-block args must be forwarded to `scf.condition`, either in order or as a valid permutation. The compare must be signed less-than or signed greater-than with one operand a before-block argument and the other dominating the loop; the block argument becomes the induction variable and the other value is the upper bound. The induction variable must only feed the compare and condition argument. In the after region, the corresponding yielded value must be an `arith.addi` of the forwarded induction value and an externally defined step. The code creates an `scf.for`, moves the after body into its body with the for IV placed in the original induction argument position, rewrites the yield to skip the induction variable, computes the final induction value after the loop, reconstructs all original while results, and replaces the while op.

## Dependencies
The file depends on arith ops, SCF IR, SCF pattern declarations, dominance analysis, and pattern rewriting.

## Integration Points
The public helper can be used by direct transforms, while `populateUpliftWhileToForPatterns` plugs into greedy pattern pipelines. The resulting `scf.for` is friendlier to SCF canonicalization, loop tiling, pipelining, peeling, and lowerings that do not reason well about while loops.

## Risks
The matcher is intentionally strict: it only supports a single compare in the before block, signed `slt`/`sgt`, direct argument forwarding or permutation, and an `addi` step in the after block. The code has a TODO for `subi` support. Final induction-value reconstruction assumes positive-style counting semantics and uses signed division. Incorrectly matched reordered arguments would corrupt result ordering, so the permutation logic is critical.

## Test/build signals
Tests should cover straightforward increasing loops, reversed compare form, argument reordering, non-induction loop-carried values, rejection of non-single before bodies, unsupported predicates, invalid forwarding, missing add step, internally defined bounds/steps, and result reconstruction. Build coverage requires arith, SCF, dominance, and pattern infrastructure.
