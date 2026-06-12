# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/Transforms/MultiBuffer.cpp

## Purpose
This file implements the MemRef multi-buffering utility, expanding a temporary allocation with an extra leading buffer dimension and rotating loop iterations across slices. The goal is to remove loop-carried dependencies through temporary buffers.

## Important APIs/data structures
The exported functions are `mlir::memref::multiBuffer(RewriterBase &, memref::AllocOp, unsigned, bool)` and the overload that creates an `IRRewriter`. Internal helpers include `overrideBuffer` and `replaceUsesAndPropagateType`. The implementation relies on `LoopLikeOpInterface`, `DominanceInfo`, `memref::AllocOp`, `memref::SubViewOp`, view-like MemRef ops, affine apply generation, and debug logging.

## Control Flow
The transform searches alloc users for a candidate parent loop. With override analysis enabled, it requires a copy fully overwriting the allocation and dominating other users; with it disabled, it requires users except dealloc to be inside the loop. It then checks for a single induction variable, lower bound, step, and loop region. A new allocation is created with leading dimension equal to the buffering factor, a modular slice index is computed inside the loop, a rank-reduced subview selects the current slice, deallocs are redirected to the new allocation, uses are recursively updated with type propagation through view-like ops, and the old alloc is erased.

## Dependencies
Dependencies include Affine IR and utilities, Arith utilities, MemRef IR and transforms, dominance analysis, pattern matching, loop-like interfaces, type switching, debug support, and STL extras.

## Integration Points
The function is a library utility intended for passes that identify allocation candidates. It updates view-like users for `subview`, `expand_shape`, `collapse_shape`, and `cast`, and falls back to operand replacement for non-view users.

## Risks
The candidate analysis is described as brittle in the source comments. Static original shapes are inserted as subview sizes, so dynamic dimensions require scrutiny. Type propagation can fail for view-like ops whose result type cannot be recomputed. The modular index assumes conventional single-IV loop semantics exposed by `LoopLikeOpInterface`.

## Test/build signals
Tests should cover candidate rejection, overwrite-analysis behavior, skip-override-analysis behavior, dealloc rewriting, type propagation through subview/expand/collapse/cast, and generated modulo indexing. Build signals come from linking Affine, Arith, MemRef, and interface libraries.
