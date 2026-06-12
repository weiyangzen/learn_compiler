# Research: sources/llvm-project/mlir/lib/Transforms/BubbleDownMemorySpaceCasts.cpp

## Purpose
This file implements the pass and rewrite pattern that bubble memory-space casts down into consumer operations. The goal is to let operations that implement `MemorySpaceCastConsumerOpInterface` absorb or rewrite casts closer to their uses.

## Important APIs/data structures
`BubbleDownCastsPattern` is an `OpInterfaceRewritePattern<MemorySpaceCastConsumerOpInterface>`. The pass class is generated from `GEN_PASS_DEF_BUBBLEDOWNMEMORYSPACECASTS`. The public population API is `populateBubbleDownMemorySpaceCastPatterns(RewritePatternSet &, PatternBenefit)`.

## Control Flow
The pattern calls `op.bubbleDownCasts(rewriter)`. Failure means no rewrite. A successful `std::nullopt` result marks the operation modified in place without replacing results. A successful vector result replaces the operation with the returned values. The pass builds a pattern set, populates it with the pattern, and applies it greedily to the current operation, signaling pass failure if greedy rewriting fails.

## Dependencies
It depends on MLIR pattern matching, `MemorySpaceCastConsumerOpInterface`, pass infrastructure, greedy pattern rewriting, and generated pass declarations.

## Integration Points
Dialect or operation implementations integrate by implementing `MemorySpaceCastConsumerOpInterface::bubbleDownCasts`. Other passes can reuse the rewrite by calling `populateBubbleDownMemorySpaceCastPatterns`.

## Risks
Correctness depends on each interface implementation returning replacement values that match the original operation results. The in-place success path uses an empty modification callback, so interface implementations must have performed the necessary mutation through the rewriter. Greedy application may expose cyclic rewrites if interface implementations are not convergent.

## Test/build signals
Tests should exercise consumers that replace results, mutate in place, fail to rewrite, and interact with greedy convergence. Build signals include generated pass header availability and linkage with `MLIRMemOpInterfaces` and greedy rewrite utilities.
