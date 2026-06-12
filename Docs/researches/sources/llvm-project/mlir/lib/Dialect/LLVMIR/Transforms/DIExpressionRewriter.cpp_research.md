# Research: sources/llvm-project/mlir/lib/Dialect/LLVMIR/Transforms/DIExpressionRewriter.cpp

## Purpose
This file implements a small pattern-driven rewriter for `LLVM::DIExpressionAttr` operator sequences. It provides the reusable engine used by debug-info legalization patterns.

## Important APIs/data structures
`DIExpressionRewriter::addPattern` stores `std::unique_ptr<ExprRewritePattern>` instances. `DIExpressionRewriter::simplify` takes a `DIExpressionAttr` and an optional maximum rewrite count. It uses a `std::deque` of pending operators, a `SmallVector` result prefix, and pattern `match`/`replace` hooks.

## Control Flow
The simplify loop checks patterns against the front of the pending operator deque. On a match, it erases the matched range, inserts the replacement at the front, increments the rewrite count, and restarts pattern matching. If no pattern matches, the current front operator is finalized into the result. If the optional rewrite limit is reached, the remaining pending operators are appended unchanged and a debug log message is emitted.

## Dependencies
The implementation depends on `DIExpressionRewriter.h`, LLVM debug logging, and MLIR LLVM dialect debug-info attribute types. It is independent of any particular rewrite pattern.

## Integration Points
`DIExpressionLegalization.cpp` uses this engine to simplify all DI expressions recursively. Additional debug-info canonicalization patterns can be registered without changing the engine.

## Risks
Patterns that replace a prefix with another matching prefix can loop unless callers provide a rewrite limit or pattern authors guarantee progress. Pattern order matters because the first matching pattern wins. The engine only matches at the current front of the pending deque, so patterns that need arbitrary subsequence matching rely on normal front advancement.

## Test/build signals
Unit-style tests should exercise no-match pass-through, single rewrite, repeated rewrite, pattern ordering, and max rewrite behavior. Integration tests should validate the attributes produced by `legalizeDIExpressionsRecursively`. Build coverage is part of `MLIRLLVMIRTransforms`.
